# Known Issues

Known roundtrip fidelity issues between Joplin Markdown and Google Docs.

## Resolved Issues

### Joplin Internal Links

**Status**: Fixed

Links using Joplin's `:/` scheme (e.g., `[text](:/resourceId)`) are now preserved through roundtrip. They are pushed as real hyperlinks to Google Docs and restored on pull. Google Docs prepends `http://` to unrecognized URL schemes, so the pull logic strips this prefix to restore the original `:/` link.

### Extra Blank Lines Between Paragraphs

**Status**: Fixed

Consecutive lines within the same Markdown paragraph (no blank line separator) now pull back without extra blank lines. The converter uses Google Docs' empty-paragraph detection (`hasPrecedingSeparator`) to distinguish between paragraphs that were separated by a blank line in the source document versus those that were adjacent. Only headings and structurally distinct elements get blank-line separation.

### Lists Absorbing Following Content

**Status**: Fixed

When multiple lists exist in a document, the `createParagraphBullets` API consumes tab characters sequentially, shifting effective positions for later requests. The converter now tracks `totalTabs` per list range and applies cumulative offsets in `buildListBulletRequests`.

## Remaining Limitations

### Mixed Ordered/Unordered List Nesting

**Status**: Google Docs API limitation

The `createParagraphBullets` API applies one bullet preset per range. There is no way to have ordered items with unordered sub-items (or vice versa) in a single API call. The converter splits mixed-type lists into separate ranges, which creates separate visual lists in Google Docs rather than one nested list with mixed types.

| Original | In Google Docs |
|----------|---------------|
| `1. Ordered\n\t- Unordered child` | Two separate lists (ordered, then unordered) |

On pull, per-level type detection works correctly — each nesting level's `glyphType`/`glyphSymbol` is checked independently.

### Callout Block Formatting

**Status**: Single-line collapse

Multi-line callout blocks collapse to single-line on roundtrip. Content is preserved but newlines between opening/closing tags are lost.

| Original | After Roundtrip |
|----------|----------------|
| `<note>\nContent\n</note>` | `<note>Content</note>` |

### Tab vs Space Indentation

**Status**: Normalization difference (no impact)

Nested lists use tab characters (`\t`) in the original Markdown but are pulled back with 4-space indentation. Both are valid Markdown and render identically.

### Dash-Style Lists

**Status**: Google Docs API limitation

The API cannot create dash-style (`glyphSymbol: "-"`) lists. Markdown dash lists (`- item`) are pushed as standard bullet points. On pull, they convert back to dash syntax using the configured marker.

## Supported Callout Types

| Type | Symbol | Color |
|------|--------|-------|
| `<note>` | ✎ | Blue (#02A4F1) |
| `<info>` | ℹ | Yellow (#E7AE1D) |
| `<question>` | ? | Pink (#F459F4) |
| `<warning>` | ⚠ | Red (#FF1744) |
| `<jarvis>` | 🤖 | Purple (#6A5ACD) |
| `<tip>` | 💡 | Green (#4CAF50) |

Unsupported HTML tags are silently dropped during conversion.
