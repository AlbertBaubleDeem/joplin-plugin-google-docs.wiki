# Image Sync Implementation

This document details the challenges encountered while implementing image synchronization from Joplin notes to Google Docs, the debugging process, and the final solution.

## Problem Statement

Joplin notes can contain images using the syntax `![alt](:/resourceId)`. When pushing notes to Google Docs, these images need to be:
1. Extracted from the Markdown
2. Uploaded to a publicly accessible location
3. Inserted into the Google Doc at the correct positions
4. Cleaned up (public access revoked) after insertion

## Challenge 1: Google Workspace Domain Policy Blocks Drive Sharing

### Initial Approach
The first approach was to upload images to Google Drive and use the `webContentLink` URL for insertion into Google Docs via `insertInlineImage`.

### Discovery
When testing, the Drive API returned success for uploads, but the Docs API failed with:
```
Error retrieving the image from the URL
```

Investigation revealed that **Google Workspace domain policies** can block external sharing of Drive files, even when the API reports success for permission changes. The domain administrator had restricted file sharing to internal users only.

### Solution
Switched to **Google Cloud Storage (GCS)** as an intermediary:
1. Upload image to a GCS bucket
2. Make the object temporarily public
3. Insert into Google Doc using the GCS public URL
4. Revoke public access after insertion
5. Bucket lifecycle policy auto-deletes objects after 1 day

## Challenge 2: Zero-Byte Uploads in Joplin Plugin Sandbox

### Symptoms
After implementing GCS uploads, the images were uploaded but with **0 bytes**:
```
Uploaded size: 0
```

The GCS API returned success, but files were empty.

### Investigation
We tried multiple approaches to pass the image data to `storage.objects.insert`:

| Approach | Result |
|----------|--------|
| `fs.createReadStream(tempFile)` | 0 bytes uploaded |
| `Readable.from(buffer)` | 0 bytes uploaded |
| Direct buffer as body | 0 bytes uploaded |

The same code worked perfectly in standalone Node.js scripts (`google-api-tests/scripts/uploadToGCS.js`), but failed inside the Joplin plugin.

### Root Cause
The **Joplin plugin sandbox** runs in an Electron environment with a modified Node.js runtime. The `googleapis` library's media upload mechanism relies on streams, but the sandboxed environment's stream handling differs from standard Node.js.

When `googleapis` attempts to read from the stream, it receives no data, resulting in 0-byte uploads.

### Solution
Bypass the `googleapis` library for uploads entirely and use **direct HTTP requests** with Node's built-in `https` module:

```typescript
const https = require('https');

const uploadResult = await new Promise((resolve, reject) => {
  const options = {
    hostname: 'storage.googleapis.com',
    path: `/upload/storage/v1/b/${bucketName}/o?uploadType=media&name=${objectName}`,
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${accessToken.token}`,
      'Content-Type': mimeType,
      'Content-Length': buffer.length,
    },
  };
  
  const req = https.request(options, (res) => {
    // Handle response...
  });
  
  req.write(buffer);  // Direct buffer write works!
  req.end();
});
```

This approach writes the buffer directly to the request, bypassing any stream abstraction issues.

## Challenge 3: Image Position Calculation Bug

### Symptoms
After fixing uploads, images appeared in the Google Doc but at **wrong positions** - shifted from where they should be.

### Investigation
The image positioning logic works as follows:
1. Extract images from Markdown, replace with unique placeholders
2. Convert Markdown to plain text (placeholders remain)
3. Find placeholder positions in plain text
4. Remove placeholders, calculate final positions
5. Insert images at those positions in Google Doc

### Root Cause
The `calculateImagePositions` function had a subtle bug. It was:
1. Finding placeholders in a `tempText` variable
2. Removing each placeholder from `tempText` after finding it
3. Tracking positions in `placeholderRemovals` array
4. Adjusting positions based on "prior removals"

The problem: positions in `placeholderRemovals` were recorded from **different versions** of `tempText` (shrinking with each removal). When comparing positions to determine adjustments, we were comparing apples to oranges.

**Buggy code:**
```typescript
for (const img of images) {
  const placeholderPos = tempText.indexOf(placeholder);  // Position in current tempText
  placeholderRemovals.push({ position: placeholderPos, length: placeholder.length });
  
  // BUG: Comparing positions from different tempText versions
  for (const prior of placeholderRemovals.slice(0, -1)) {
    if (prior.position < placeholderPos) {
      adjustedPos -= prior.length;
    }
  }
  
  tempText = tempText.substring(0, placeholderPos) + tempText.substring(...);  // Shrinks!
}
```

### Solution
Find **ALL** placeholder positions in the **original** text first, then calculate adjustments:

```typescript
// Step 1: Find ALL positions in ORIGINAL text
for (const img of images) {
  const pos = plainText.indexOf(placeholder);  // Original text, not tempText
  placeholderInfos.push({ originalPosition: pos, length: placeholder.length, image: img });
}

// Step 2: Sort by position
placeholderInfos.sort((a, b) => a.originalPosition - b.originalPosition);

// Step 3: Calculate clean positions with cumulative removal
let cumulativeRemoval = 0;
for (const info of placeholderInfos) {
  const cleanPosition = info.originalPosition - cumulativeRemoval;
  imageRanges.push({ position: cleanPosition, ... });
  cumulativeRemoval += info.length;
}
```

This ensures all position calculations are relative to the original text, making adjustments deterministic.

## Challenge 4: Debug Logging in Joplin Plugins

### Problem
Standard `console.log()` from TypeScript modules compiled to the plugin doesn't appear in Joplin's DevTools console. This made debugging extremely difficult.

### Discovery
Joplin plugins run in a Node.js subprocess, separate from the Electron renderer. Console output goes to the subprocess's stdout, not the renderer's DevTools.

### Solution
Implemented an in-memory debug log that's returned to the caller:

```typescript
// In pushNote.ts
const debugLines: string[] = [];

function debugLog(message: string) {
  debugLines.push(message);
}

// At end of function
return { newRevisionId, debugLog: debugLines };
```

The runtime can then display this in a dialog:
```javascript
const result = await pushNote({ j, installDir, dataDir });
await j.views.dialogs.showMessageBox('Debug Log:\n' + result.debugLog.join('\n'));
```

## Challenge 5: Joplin Resource Data Format

### Problem
When fetching image data from Joplin using `j.data.get(['resources', resourceId, 'file'])`, the data wasn't in the expected format.

### Discovery
The API returns an object with this structure:
```javascript
{
  type: 'attachment',
  body: { 0: 137, 1: 80, 2: 78, 3: 71, ... }  // PNG magic bytes
}
```

Not a Buffer, not a base64 string, but an object with numeric keys mapping to byte values.

### Solution
Convert the object to a Buffer:
```typescript
if (resourceData?.type === 'attachment' && resourceData.body) {
  const buffer = Buffer.from(Object.values(resourceData.body) as number[]);
  return buffer.toString('base64');
}
```

## Challenge 6: WebP and Other Modern Image Formats

### Problem
Many images in Joplin notes are in **WebP format** (common from web clipping and screenshots). Google Docs API only accepts PNG, JPEG, and GIF. Attempting to insert a WebP image results in:
```
Invalid requests[0].insertInlineImage: There was a problem retrieving the image.
```

### Attempted Solutions

| Approach | Result |
|----------|--------|
| `sharp` library | Failed - requires native binaries not compatible with plugin sandbox |
| `jimp` with `@jimp/wasm-webp` | Failed - WASM module resolution issues in sandbox |
| Pure JS WebP decoder | No viable pure-JS options available |

### Working Solution: Canvas API
Since Joplin runs on **Electron** (Chromium-based), we have access to the browser's Canvas API, which can decode WebP natively:

```typescript
async function convertToPngUsingCanvas(
  imageData: string,  // base64
  sourceMime: string,
  debugLog?: (msg: string) => void
): Promise<string> {
  return new Promise((resolve, reject) => {
    const img = new Image();
    
    img.onload = () => {
      const canvas = document.createElement('canvas');
      canvas.width = img.width;
      canvas.height = img.height;
      
      const ctx = canvas.getContext('2d');
      ctx.drawImage(img, 0, 0);
      
      const pngDataUrl = canvas.toDataURL('image/png');
      const base64 = pngDataUrl.split(',')[1];
      resolve(base64);
    };
    
    img.onerror = reject;
    img.src = `data:${sourceMime};base64,${imageData}`;
  });
}
```

**Key insight:** No external libraries needed! The browser engine handles WebP decoding internally.

### Supported Formats

| Format | Direct Support | Auto-Converted |
|--------|---------------|----------------|
| PNG | ✅ | - |
| JPEG | ✅ | - |
| GIF | ✅ | - |
| WebP | ❌ | ✅ → PNG |
| BMP | ❌ | ✅ → PNG |
| TIFF | ❌ | ✅ → PNG |
| AVIF | ❌ | ✅ → PNG |

## Final Architecture

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  Joplin Note    │     │  GCS Bucket      │     │  Google Doc     │
│  (Markdown +    │────▶│  (Temp public   │────▶│  (Embedded      │
│   Images)       │     │   URLs)          │     │   Images)       │
└─────────────────┘     └──────────────────┘     └─────────────────┘
        │                       │                        │
        ▼                       ▼                        ▼
   extractImages()         uploadImageToGCS()      insertInlineImage
   calculateImagePositions()   (direct HTTP)          (Docs API)
```

## Key Files Modified

| File | Purpose |
|------|---------|
| `converter/image-extractor.ts` | Extract images, calculate positions |
| `imageHandler.ts` | GCS upload, cleanup, request building |
| `commands/pushNote.ts` | Orchestrate the push flow with images |
| `services/settings.ts` | Read GCS bucket name from .env |

## Lessons Learned

1. **Joplin plugin sandbox is not standard Node.js** - Streams and file operations may behave differently. Test inside the actual plugin environment, not just standalone scripts.

2. **Google Workspace policies can silently block operations** - APIs may return success even when domain policies prevent the intended action.

3. **Position calculations in shrinking strings are tricky** - Always work with positions relative to a fixed reference (original text).

4. **Debug logging needs special handling in plugins** - Build a logging mechanism that returns data to the caller for display.

5. **Joplin's resource API has a unique format** - The `body` object needs special handling to convert to a Buffer.

6. **Electron provides browser APIs** - Don't reach for npm packages when browser-native APIs (Canvas, Image) can solve the problem. Chromium's built-in decoders support WebP, AVIF, and other modern formats.

## Configuration Required

Add to `.env`:
```
GCS_BUCKET_NAME=your-bucket-name
```

The GCS bucket needs:
- OAuth user must have `storage.objects.create` and `storage.objectAccessControls.*` permissions
- Bucket lifecycle policy recommended (1-day auto-delete)
- Token must include `devstorage.full_control` scope

For sharing the bucket with additional Google Workspace users (a common pitfall: the prefilled bucket name works for the original user but image sync silently fails for everyone else), see [[Sharing the GCS Bucket with Workspace Users]].

