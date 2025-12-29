# Google Docs Image API Testing Report

**Date:** December 29, 2025  
**Author:** Automated POC  
**Status:** Complete

---

## Executive Summary

This report documents the proof-of-concept testing for inserting images into Google Docs via the API. The goal was to determine the feasibility of syncing Joplin note images to Google Docs.

**Key Finding:** The Google Docs API requires images to be **publicly accessible via URL**. Google Workspace domain policies may block public sharing, requiring alternative approaches.

---

## Objective

Validate the workflow for inserting local images into Google Docs:
1. Upload image to Google Drive
2. Make image publicly accessible
3. Insert into Google Doc using `insertInlineImage` API
4. Revoke public access (security)

---

## API Reference

### InsertInlineImageRequest

The Google Docs API provides the `insertInlineImage` request within `batchUpdate`:

```javascript
{
  insertInlineImage: {
    location: { index: 1 },      // Position in document
    uri: "https://...",          // Must be publicly accessible
    objectSize: {                // Optional dimensions
      height: { magnitude: 200, unit: 'PT' },
      width: { magnitude: 200, unit: 'PT' }
    }
  }
}
```

**Documentation:** https://developers.google.com/docs/api/how-tos/images

### Key Constraint

> "The image must be publicly accessible. If your image is on a private server, you'll need to upload it to a service that provides a public URL."

---

## Test Environment

| Component | Details |
|-----------|---------|
| Node.js | v22.x |
| googleapis | v159.0.0 |
| OAuth Scopes | `drive.file`, `drive`, `documents` |
| Account Type | Google Workspace |

---

## Test Cases

### Test 1: Upload Image to Drive

**Objective:** Verify local image can be uploaded to Google Drive.

**Code:**
```javascript
const uploadRes = await drive.files.create({
  requestBody: {
    name: `temp_${Date.now()}_${fileName}`,
  },
  media: {
    mimeType: 'image/png',
    body: fs.createReadStream(imagePath),
  },
  fields: 'id,name,webContentLink',
});
```

**Result:** ✅ SUCCESS  
Images upload successfully and receive a Drive file ID.

---

### Test 2: Create Public Permission

**Objective:** Make uploaded image publicly accessible.

**Code:**
```javascript
const permRes = await drive.permissions.create({
  fileId: uploadedFileId,
  requestBody: {
    role: 'reader',
    type: 'anyone',  // Truly public
  },
  fields: 'id',
});
```

**Result:** ❌ FAILED  
```
Error: The user does not have sufficient permissions for this file.
```

**Cause:** Google Workspace domain policy blocks public ("anyone") sharing.

---

### Test 3: Domain-Wide Permission (Fallback)

**Objective:** Share within Workspace domain as alternative.

**Code:**
```javascript
const domainPermRes = await drive.permissions.create({
  fileId: uploadedFileId,
  requestBody: {
    role: 'reader',
    type: 'domain',
    domain: 'your-domain.com',
  },
  fields: 'id',
});
```

**Result:** ✅ SUCCESS (permission created)  
**But:** Still not public enough for Docs API to fetch.

---

### Test 4: Insert Image from Domain-Shared URL

**Objective:** Test if domain-shared URL works with Docs API.

**URL Formats Tested:**
1. `https://lh3.googleusercontent.com/d/{fileId}`
2. `https://drive.google.com/uc?export=view&id={fileId}`
3. `https://drive.google.com/uc?id={fileId}`
4. `webContentLink` from Drive API

**Result:** ❌ FAILED  
```
Error: Invalid requests[0].insertInlineImage: There was a problem retrieving 
the image. The provided image should be publicly accessible, within size 
limit, and in supported formats.
```

**Cause:** Domain-shared URLs still require authentication. Google's servers cannot fetch them.

---

### Test 5: Insert Image from Public URL

**Objective:** Verify API works with truly public URLs.

**Code:**
```javascript
await docs.documents.batchUpdate({
  documentId: docId,
  requestBody: {
    requests: [{
      insertInlineImage: {
        location: { index: 1 },
        uri: 'https://www.google.com/images/branding/googlelogo/2x/googlelogo_color_272x92dp.png',
      },
    }],
  },
});
```

**Result:** ✅ SUCCESS  
Image inserted successfully from public URL.

---

## Results Summary

| Test | Description | Result |
|------|-------------|--------|
| 1 | Upload to Drive | ✅ Pass |
| 2 | Public permission (anyone) | ❌ Blocked by Workspace |
| 3 | Domain permission | ✅ Pass (but insufficient) |
| 4 | Insert from domain URL | ❌ Fail (auth required) |
| 5 | Insert from public URL | ✅ Pass |

---

## Workflow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    IMAGE INSERT WORKFLOW                        │
└─────────────────────────────────────────────────────────────────┘

┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  Joplin  │     │  Google  │     │  Google  │     │  Google  │
│  Image   │────▶│  Drive   │────▶│  Public  │────▶│  Docs    │
│  (local) │     │  Upload  │     │   URL    │     │  Insert  │
└──────────┘     └──────────┘     └──────────┘     └──────────┘
                      │                │
                      ▼                ▼
                 ┌─────────┐     ┌─────────────┐
                 │ File ID │     │ Permission  │
                 └─────────┘     │  (anyone)   │
                                 └─────────────┘
                                       │
                                       ▼
                                 ┌─────────────┐
                                 │   BLOCKED   │ ◀── Workspace Policy
                                 │ on Workspace│
                                 └─────────────┘
```

---

## Conclusions

1. **The API works correctly** when given a truly public URL.

2. **Google Workspace restricts public sharing** via domain policies. This is a security feature, not an API limitation.

3. **Domain-wide sharing is insufficient** - the Docs API fetches images server-side, requiring zero authentication.

4. **The planned workflow cannot work** on Google Workspace accounts with public sharing disabled.

---

## Recommendations

### For Development/Testing

1. **Use a personal Gmail account** for testing - these allow public sharing.

2. **Use external image hosting** (e.g., Imgur, CloudFlare R2 with public bucket) to bypass Drive sharing restrictions.

### For Production

| Approach | Pros | Cons |
|----------|------|------|
| **External hosting** | Works everywhere | Requires additional service |
| **Gmail accounts** | Simple | Workspace users excluded |
| **Service account + domain delegation** | Enterprise-friendly | Complex setup |
| **User enables public sharing** | No code changes | Requires admin action |

### Suggested Implementation Path

1. **Phase 1:** Support Gmail users with Drive upload + public sharing + revoke pattern
2. **Phase 2:** Add optional external image host (Cloudflare R2 / S3)
3. **Phase 3:** Document Workspace admin requirements for enterprise users

---

## Files Created

| File | Purpose |
|------|---------|
| `scripts/insertImage.js` | POC script for image insertion |
| `docs/IMAGE_API_TESTING_REPORT.md` | This report |

---

## Usage

```bash
# Insert from local file (requires public sharing)
npm run insertImage -- <docId> <localImagePath> [index]

# Insert from public URL (always works)
npm run insertImage -- <docId> <publicUrl> [index]

# Example with public URL
npm run insertImage -- 1Uly19L... "https://example.com/image.png" 1
```

---

## Appendix: OAuth Scopes Required

```javascript
const scopes = [
  'https://www.googleapis.com/auth/drive.file',  // Upload files
  'https://www.googleapis.com/auth/drive',       // Manage sharing
  'https://www.googleapis.com/auth/documents',   // Docs read/write
];
```

Note: `drive` scope is needed for creating public permissions. `drive.file` alone is insufficient for sharing operations on some Workspace configurations.

---

*End of Report*

