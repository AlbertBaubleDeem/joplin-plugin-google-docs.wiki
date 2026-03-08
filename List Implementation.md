# Google Docs List Implementation

This document describes the Google Docs API behavior for lists discovered through testing, and outlines the implementation plan for native list support in the Joplin-Google Docs plugin.

## Table of Contents

1. [Google Docs API List Behavior](#google-docs-api-list-behavior)
2. [Markdown to Google Docs (Push)](#markdown-to-google-docs-push)
3. [Google Docs to Markdown (Pull)](#google-docs-to-markdown-pull)
4. [Configuration](#configuration)
5. [Implementation Plan](#implementation-plan)
6. [Known Limitations](#known-limitations)

---

## Google Docs API List Behavior

### Overview

The Google Docs API provides two main operations for list management via `documents.batchUpdate`:

| Operation | Purpose |
|-----------|---------|
| `createParagraphBullets` | Apply list formatting to a range of paragraphs |
| `deleteParagraphBullets` | Remove list formatting from a range of paragraphs |

### Key Findings

1. **Text Format for Lists**
   - List item prefixes (`- `, `* `, `+ `, `1. `) must NOT be in the document text
   - Nesting is achieved using tab characters (`\t`) at the start of list items
   - Each `\t` represents one nesting level (consumed by the API when applying bullets)

2. **Range Calculation**
   - `startIndex`: Position where list content begins
   - `endIndex`: Position BEFORE the trailing newline character
   - **Critical**: Including the trailing newline causes an extra empty bullet item

3. **Available Bullet Presets**
   - Unordered: `BULLET_DISC_CIRCLE_SQUARE` (standard bullet points: •, ○, ■)
   - Ordered: `NUMBERED_DECIMAL_NESTED` (hierarchical: 1, 1.1, 1.1.1)
   - **Limitation**: Dash-style lists (`glyphSymbol: "-"`) cannot be created via API

4. **Adjacent Lists Behavior**
   - Adjacent lists with different presets automatically receive different `listId`s
   - No separator paragraph is required between different list types
   - The API distinguishes lists by their preset, not by explicit separation

5. **Clearing Inherited List State**
   - When editing existing documents, paragraphs may inherit list formatting
   - Must clear bullets from entire document range including trailing paragraph
   - Use full `documentEndIndex`, not `documentEndIndex - 1`

### Example: Creating a Bulleted List

```javascript
// Step 1: Insert plain text with \t for nesting (no list prefixes)
await docs.documents.batchUpdate({
  documentId,
  requestBody: {
    requests: [{
      insertText: {
        location: { index: 1 },
        text: "Item 1\nItem 2\n\tNested item\n"
      }
    }]
  }
});

// Step 2: Apply bullets to the inserted range
await docs.documents.batchUpdate({
  documentId,
  requestBody: {
    requests: [{
      createParagraphBullets: {
        range: { startIndex: 1, endIndex: 27 },  // Exclude trailing \n
        bulletPreset: 'BULLET_DISC_CIRCLE_SQUARE'
      }
    }]
  }
});
```

---

## Markdown to Google Docs (Push)

### Conversion Flow

1. **Parse Markdown** → Detect list items by prefix (`- `, `* `, `+ `, `1. `, `2. `, etc.)
2. **Strip Prefixes** → Remove list markers from text
3. **Convert Indentation** → Transform markdown indentation (4 spaces or 1 tab) to `\t`
4. **Track Ranges** → Record start/end positions of each list block
5. **Insert Plain Text** → Send text without list markers to Google Docs
6. **Apply Bullets** → Use `createParagraphBullets` on recorded ranges

### List Detection Rules

| Markdown Pattern | Detection | Preset |
|------------------|-----------|--------|
| `- item` | Unordered | `BULLET_DISC_CIRCLE_SQUARE` |
| `* item` | Unordered | `BULLET_DISC_CIRCLE_SQUARE` |
| `+ item` | Unordered | `BULLET_DISC_CIRCLE_SQUARE` |
| `1. item` | Ordered | `NUMBERED_DECIMAL_NESTED` |
| `    - nested` | Nested unordered (level 1) | Same preset, nesting via `\t` |
| `        - deep` | Nested unordered (level 2) | Same preset, nesting via `\t\t` |

### Range Tracking

```
Markdown:
# Heading

- Item 1
- Item 2
    - Nested

1. Step 1
2. Step 2

Plain text output:
"Heading\nItem 1\nItem 2\n\tNested\nStep 1\nStep 2\n"

Ranges to track:
- Unordered: { startIndex: 9, endIndex: 32, preset: BULLET_DISC_CIRCLE_SQUARE }
- Ordered: { startIndex: 32, endIndex: 46, preset: NUMBERED_DECIMAL_NESTED }
```

---

## Google Docs to Markdown (Pull)

### Reading List Properties

When pulling from Google Docs, each paragraph may have a `bullet` property:

```javascript
paragraph.bullet = {
  listId: "kix.abc123",      // Unique list identifier
  nestingLevel: 0,           // 0 = top level, 1 = first indent, etc.
  textStyle: { ... }
}
```

List definitions are in `document.lists[listId].listProperties.nestingLevels[n]`:

```javascript
nestingLevels[0] = {
  glyphType: "DECIMAL",      // For ordered lists
  glyphSymbol: "-",          // For dash-style unordered (rare)
  // ... other properties
}
```

### Determining List Type

| `glyphType` | `glyphSymbol` | List Type |
|-------------|---------------|-----------|
| `DECIMAL`, `ALPHA`, `ROMAN` | - | Ordered |
| `GLYPH_TYPE_UNSPECIFIED` | `-` | Unordered (dash) |
| `GLYPH_TYPE_UNSPECIFIED` | (other) | Unordered (bullet) |

### Conversion to Markdown

1. **Detect List Type** → Check `glyphType` and `glyphSymbol`
2. **Calculate Indentation** → `nestingLevel * 4` spaces (or tabs based on config)
3. **Apply Prefix** → Use configured marker (`-`, `*`, `+`) or number (`1.`, `2.`)
4. **Preserve Nesting** → Maintain hierarchy via indentation

### Example Conversion

Google Docs structure:
```
Paragraph 1: bullet.listId="kix.1", nestingLevel=0, glyphType=GLYPH_TYPE_UNSPECIFIED
Paragraph 2: bullet.listId="kix.1", nestingLevel=1, glyphType=GLYPH_TYPE_UNSPECIFIED
Paragraph 3: bullet.listId="kix.2", nestingLevel=0, glyphType=DECIMAL
```

Markdown output (with `-` as default marker):
```markdown
- Item 1
    - Nested item
1. Ordered item
```

---

## Configuration

### User Preferences in `md-mapping.json`

```json
{
  "list": {
    "unorderedMarker": "-"
  }
}
```

**Supported Values**: `-`, `*`, `+`

**Default**: `-` (dash)

### Behavior

- **Push**: All unordered list types (`-`, `*`, `+`) → `BULLET_DISC_CIRCLE_SQUARE`
- **Pull**: All unordered list types → Configured marker (default `-`)

---

## Implementation Plan

### Phase 1: IR Types Update

1. Add `ListRange` type to track list positions
2. Add `listType` property to `Paragraph` in IR
3. Add list configuration to `ConverterConfig`

### Phase 2: Markdown to IR (`md-to-ir.ts`)

1. Detect list items by prefix pattern
2. Record list type (ordered/unordered) and nesting level
3. Strip prefix from text content
4. Convert indentation to nesting level count

### Phase 3: IR to Plain Text (`ir-to-docs.ts`)

1. Convert nesting levels to `\t` characters
2. Track list ranges during text generation
3. Build `CreateParagraphBulletsRequest` for each list block
4. Calculate correct `endIndex` (exclude trailing newline)

### Phase 4: Docs to IR (`docs-to-ir.ts`)

1. Read `paragraph.bullet` properties
2. Determine list type from `glyphType`/`glyphSymbol`
3. Set `listType` and `nestingLevel` in IR paragraph

### Phase 5: IR to Markdown (`ir-to-md.ts`)

1. Generate indentation from nesting level
2. Apply configured unordered marker or sequential numbers
3. Output properly formatted markdown lists

### Phase 6: Integration (`pushNote.ts`, `pullNote.ts`)

1. Pass list ranges to `buildDocsStyleUpdateRequests`
2. Apply bullet requests after text insertion
3. Handle list conversion during pull

---

## Known Limitations

### Cumulative Tab Offset in Multi-List Documents

**Issue Discovered**: When a document contains multiple lists, the second list and all subsequent content would be absorbed into the first list, or the API would return "Index N must be less than the end index of the referenced segment" errors.

**Example**: A document with both unordered and ordered lists:
```markdown
- bullet 1
- bullet 2

## Heading (gets absorbed as list item 3)

1. number 1
2. number 2
```

**Root Cause**: The `createParagraphBullets` API consumes tab characters (`\t`) used for nesting. When multiple list requests are sent in a single `batchUpdate`, the API processes them sequentially. Tabs consumed by the first request shift effective document positions for all subsequent requests. Our indices were calculated against the original plain text, but the document had shrunk.

For example, if the first list has 6 tabs for nesting:
- After Request 1 executes, the document is 6 characters shorter
- Request 2's `startIndex` and `endIndex` now point to the wrong positions
- This causes the range to "touch" the wrong paragraphs

**Resolution**: Track `totalTabs` per `ListRange` and compute cumulative offsets in `buildListBulletRequests`. Each request's indices are adjusted by the total tabs consumed by all preceding list ranges.

```typescript
// In buildListBulletRequests()
let cumulativeTabsConsumed = 0;
return listRanges.map(range => {
  const adjustedStart = range.startIndex - cumulativeTabsConsumed;
  const adjustedEnd = range.endIndex - cumulativeTabsConsumed;
  cumulativeTabsConsumed += range.totalTabs;
  return { createParagraphBullets: { range: { startIndex: adjustedStart + 1, endIndex: adjustedEnd }, ... } };
});
```

This replaced the earlier approach of subtracting `maxNesting` from `endIndex` in `closeCurrentList()`, which was a workaround that failed for documents with multiple lists.

---

### Dash-Style Lists in Google Docs

- **API Limitation**: Cannot create dash-style (`glyphSymbol: "-"`) lists via API
- **Workaround**: Accept visual degradation to bullet points (`•`) on push
- **Round-trip**: Dash lists from Google Docs convert to markdown dashes, then back to bullet points

### Mixed Marker Lists

- Markdown allows mixing `-`, `*`, `+` in same list
- Google Docs cannot represent this distinction
- **Behavior**: All markers normalize to user's configured default

### Plain Text Bullets

- Unicode bullet characters (`•`, `◦`, `▪`) in markdown are NOT converted to native lists
- They remain as plain text characters
- Only standard markdown syntax triggers list conversion

### Ordered List Numbering

- Google Docs uses `NUMBERED_DECIMAL_NESTED` format (1, 1.1, 1.1.1)
- Markdown uses simple sequential numbers (1., 2., 3.)
- Nested ordered lists in Google Docs show as 1.1, 1.2 but convert to standard markdown

### Whitespace Handling Investigation

**Hypothesis Tested**: Google Docs strips/normalizes whitespace (tabs, trailing spaces) during `insertText`, causing document length discrepancy.

**Test Results** (from `testWhitespaceNormalization.js`):

| Test Case | Input Length | Doc EndIndex | Discrepancy |
|-----------|-------------|--------------|-------------|
| Basic text | 12 | 14 | +1 (longer) |
| Tabs for nesting | 24 | 26 | +1 (longer) |
| Blank lines with tabs | 38 | 40 | +1 (longer) |
| Trailing whitespace | 39 | 41 | +1 (longer) |
| Full nested structure | 75 | 77 | +1 (longer) |

**Findings**:
1. **Hypothesis REJECTED**: Google Docs does NOT strip whitespace
2. All tabs, trailing spaces, and blank lines with tabs are preserved exactly
3. Google Docs ADDS a trailing newline (+1 character) to every insertion
4. Document is always 1 character LONGER than input, not shorter

**Root Cause Identified**: The discrepancy is caused by **tab consumption during bullet formatting**.

When `createParagraphBullets` is applied:
1. Tabs (`\t`) used for list nesting are **consumed** by the API
2. The API calculates segment boundaries AFTER consuming these tabs
3. This makes the "effective segment end" shorter than what `documents.get` reports

**Example from testing:**
```
Input: 87 characters (includes 6 tabs for nesting)
Tab body endIndex (from documents.get): 89
API segment end (for createParagraphBullets): 83
Difference: 6 = exact number of nesting tabs
```

**Error message:**
```
Index 88 must be less than the end index of the referenced segment, 83.
```

**Resolution**: Track `totalTabs` per `ListRange` and apply cumulative tab offsets in `buildListBulletRequests`. Each request's start/end indices are adjusted by the total tabs consumed by all preceding list ranges. This is the proper fix (option 2 above) — no more imprecise buffer capping.
