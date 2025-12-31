# Image Pull Implementation Research

**Status:** Research Phase  
**Date:** December 2025

---

## Overview

This document analyzes the requirements for pulling images from Google Docs back to Joplin notes, covering image extraction, resource management, and sync scenarios.

## Current State

### Push Direction (Joplin → Docs) ✅
- Images are extracted from Markdown using regex
- **Auto-converted to PNG** if in WebP/BMP/TIFF/AVIF format (via Canvas API)
- Uploaded to GCS with temporary public access
- Inserted into Google Doc at calculated positions
- GCS access revoked after insertion

**Supported Formats:**
| Format | Push Support |
|--------|-------------|
| PNG, JPEG, GIF | ✅ Direct |
| WebP, BMP, TIFF, AVIF | ✅ Auto-convert to PNG |

### Pull Direction (Docs → Joplin) ❌ NOT IMPLEMENTED
- `docs-to-ir.ts` only processes `textRun` elements
- `inlineObjectElement` elements are completely ignored
- No image data is extracted from Google Docs

---

## Google Docs Image Structure

When fetching a document with `documents.get`, images appear in two locations:

### 1. In Body Content

Images appear as `inlineObjectElement` within paragraph elements:

```json
{
  "paragraph": {
    "elements": [
      {
        "textRun": { "content": "Some text " }
      },
      {
        "inlineObjectElement": {
          "inlineObjectId": "kix.abc123def456",
          "textStyle": {}
        }
      },
      {
        "textRun": { "content": " more text" }
      }
    ]
  }
}
```

### 2. In Top-Level `inlineObjects`

The actual image data is in a top-level dictionary:

```json
{
  "inlineObjects": {
    "kix.abc123def456": {
      "inlineObjectProperties": {
        "embeddedObject": {
          "imageProperties": {
            "contentUri": "https://lh3.googleusercontent.com/...",
            "sourceUri": "https://storage.googleapis.com/..."
          },
          "size": {
            "height": { "magnitude": 200, "unit": "PT" },
            "width": { "magnitude": 300, "unit": "PT" }
          },
          "title": "Image title",
          "description": "Alt text"
        }
      }
    }
  }
}
```

### Key Fields

| Field | Description |
|-------|-------------|
| `inlineObjectId` | Unique ID within the document (e.g., `kix.abc123`) |
| `contentUri` | Google-hosted URL for the embedded image |
| `sourceUri` | Original source URL (if inserted via URL) |
| `title` | Image title |
| `description` | Alt text for accessibility |

---

## Joplin Resource API

### Creating Resources

To create a new resource in Joplin from binary data:

```typescript
// Method 1: From a file path
const resource = await joplin.data.post(
  ['resources'],
  null,
  { title: 'image.png', mime: 'image/png' },
  [{ path: '/tmp/downloaded-image.png' }]
);

// Method 2: From base64 (via Data API)
// Note: This may require writing to temp file first
```

### Linking Resource to Note

After creating a resource, insert Markdown syntax:
```markdown
![alt text](:/resourceId)
```

### Querying Existing Resources

```typescript
// Check if resource exists
const resource = await joplin.data.get(['resources', resourceId]);

// Get all resources for a note
const resources = await joplin.data.get(['notes', noteId, 'resources']);
```

---

## Sync Scenarios

### Scenario 1: Image Position Changed

**Situation:** User moves an existing image to a different location in Google Docs.

**Detection:**
- Image still exists in `inlineObjects` with same dimensions/content
- Position in document has changed

**Handling:**
1. Identify image by content hash or metadata
2. Find corresponding Joplin resource ID
3. Update Markdown to place `![](:/resourceId)` at new position
4. Don't re-download the image

**Mapping Requirement:** Need to track `inlineObjectId` ↔ `resourceId` mapping.

---

### Scenario 2: New Image Added in Google Docs

**Situation:** User pastes or inserts a new image in Google Docs.

**Detection:**
- `inlineObjectId` in document has no mapping to a Joplin resource
- Image appears in `inlineObjects` dictionary

**Handling:**
1. Download image from `contentUri`
2. Create new Joplin resource via API
3. Insert `![](:/newResourceId)` at correct position in Markdown
4. Store mapping: `inlineObjectId` ↔ `newResourceId`

**Challenge:** `contentUri` may require authentication or be temporary.

---

### Scenario 3: Image Deleted from Google Docs

**Situation:** User deletes an image from the Google Doc.

**Detection:**
- Mapped `inlineObjectId` no longer appears in document content
- Or `inlineObjects` dictionary no longer contains the ID

**Handling:**
1. Remove `![](:/resourceId)` from Markdown
2. Optionally delete the Joplin resource (or keep as orphan)
3. Remove from mapping

**Consideration:** Should orphaned resources be deleted? User preference?

---

### Scenario 4: Image Replaced in Google Docs

**Situation:** User deletes one image and adds a different one at same position.

**Detection:**
- Old `inlineObjectId` missing
- New `inlineObjectId` present at similar position

**Handling:**
- Treat as Scenario 3 + Scenario 2
- Delete old reference, create new resource

---

### Scenario 5: Same Image, Different Object ID

**Situation:** Re-syncing after a push may create new `inlineObjectId` for the same image.

**Detection:**
- Content is identical (hash match)
- But `inlineObjectId` is different

**Handling:**
- Use content hashing to identify duplicates
- Update mapping without re-downloading

---

## Proposed Architecture

### Image Mapping Structure

Extend the existing mapping to track images:

```typescript
interface NoteBinding {
  fileId: string;
  tabId?: string;
  lastKnownRevisionId?: string;
  lastSyncTs?: number;
  
  // NEW: Image mapping
  images?: {
    [inlineObjectId: string]: {
      resourceId: string;       // Joplin resource ID
      contentHash?: string;     // For deduplication
      lastSyncedUri?: string;   // For change detection
    }
  }
}
```

### Pull Flow (Docs → Joplin)

```
1. Fetch document with `documents.get`
2. Extract `inlineObjects` dictionary
3. Walk content, collect image positions and IDs
4. For each inlineObjectId:
   a. Check mapping - is this image known?
   b. If new: download, create resource, add mapping
   c. If known: use existing resourceId
   d. If deleted: mark for removal
5. Build Markdown with images at correct positions
6. Update note body
7. Save updated mapping
```

### Converter Changes Required

**`docs-to-ir.ts`:**
```typescript
// In elementToParagraph, handle inlineObjectElement:
for (const el of p.elements) {
  if (el.textRun) {
    // Existing logic
  } else if (el.inlineObjectElement) {
    const objectId = el.inlineObjectElement.inlineObjectId;
    spans.push({
      text: '',  // Placeholder
      imageObjectId: objectId,  // New field
    });
  }
}
```

**New `StyledSpan` field:**
```typescript
interface StyledSpan {
  text: string;
  bold?: boolean;
  italic?: boolean;
  code?: boolean;
  link?: string;
  imageObjectId?: string;  // NEW: Reference to inline object
}
```

**`ir-to-md.ts`:**
```typescript
// When converting span with imageObjectId:
if (span.imageObjectId) {
  const resourceId = resolveImageToResource(span.imageObjectId);
  if (resourceId) {
    return `![](:/#{resourceId})`;
  }
  // Fallback: use contentUri as external link?
  return `![](${getImageUri(span.imageObjectId)})`;
}
```

---

## Implementation Phases

### Phase 1: Read Images from Docs ✅ (Research)
- Understand `inlineObjectElement` and `inlineObjects` structure
- Document contentUri access patterns

### Phase 2: Basic Pull Without Mapping
- Download all images on every pull
- Create new resources each time
- Simple but wasteful

### Phase 3: Image Mapping
- Track `inlineObjectId` ↔ `resourceId`
- Reuse existing resources when possible
- Handle position changes

### Phase 4: Content-Based Deduplication
- Hash image content
- Detect same image with different object IDs
- Avoid duplicate resources

### Phase 5: Image Deletion Handling
- Detect removed images
- Optionally clean up orphaned resources

---

## Open Questions

1. **contentUri Accessibility:** Is the `contentUri` publicly accessible or does it require auth?

2. **Image Dimensions:** Should we preserve image dimensions in Markdown? (Joplin supports `![alt](:/id =WxH)`)

3. **Orphan Cleanup:** When an image is deleted from Docs, should we delete the Joplin resource?

4. **Conflict Resolution:** What if both Joplin and Docs have different images at the same position?

5. **External Images:** If someone inserts an external URL image in Docs, should we download and internalize it?

6. **Image Format on Pull:** Google Docs may serve images in various formats via `contentUri`. Should we convert to a standard format (PNG) for consistency, or preserve the original format?

---

## Testing Script Needed

Create a script to explore the `inlineObjects` structure:

```javascript
// scripts/inspectDocImages.js
const doc = await docs.documents.get({ documentId: docId });

console.log('=== Inline Objects ===');
console.log(JSON.stringify(doc.data.inlineObjects, null, 2));

console.log('=== Content with Images ===');
for (const element of doc.data.body.content) {
  if (element.paragraph) {
    for (const el of element.paragraph.elements) {
      if (el.inlineObjectElement) {
        console.log('Found image:', el.inlineObjectElement.inlineObjectId);
      }
    }
  }
}
```

---

## References

- [Google Docs API: InlineObject](https://developers.google.com/docs/api/reference/rest/v1/documents#InlineObject)
- [Joplin Plugin API: Data API](https://joplinapp.org/api/references/plugin_api/classes/joplindata.html)
- [[Image Sync Implementation]] - Push direction documentation
- [[Image API Testing Report]] - Initial API testing

---

*End of Research Document*

