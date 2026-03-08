# Known Issues

Known roundtrip fidelity issues between Joplin Markdown and Google Docs. These are inherent limitations of the Google Docs API or differences between the two formats.

## Joplin Internal Links

**Status**: Not preserved on roundtrip

Links using Joplin's `:/` scheme (e.g., `[text](:/resourceId)`) become plain text after push-pull. Google Docs does not recognize `:/` as a valid URL scheme, so the link text is preserved but the target is lost.

| Direction | Behavior |
|-----------|----------|
| Push | Link text appears as plain text (no hyperlink) |
| Pull | No link to restore |

**Workaround**: None currently. Internal links must be re-added manually after pull.

## Extra Blank Lines Between Paragraphs

**Status**: Expected behavior

In Markdown, consecutive lines without a blank separator are part of the same paragraph. Google Docs treats every `\n`-separated line as its own paragraph. On pull, each paragraph gets a blank line separator, inflating line count.

**Impact**: Cosmetic only — content is fully preserved.

## Mixed Ordered/Unordered List Nesting

**Status**: Partial loss on pull

When unordered items are nested under ordered items (or vice versa), Google Docs may represent them all as the parent list's type. The nesting structure can be partially lost on pull.

| Original | After Roundtrip |
|----------|----------------|
| `1. Ordered\n\t- Nested unordered` | `1. Ordered\n- Nested unordered` (may lose indent) |

## Callout Block Formatting

**Status**: Single-line collapse

Multi-line callout blocks collapse to single-line on roundtrip. Content is preserved.

| Original | After Roundtrip |
|----------|----------------|
| `<note>\nContent\n</note>` | `<note>Content</note>` |

## Tab vs Space Indentation

**Status**: Normalization difference

Nested lists use tab characters (`\t`) in the original Markdown but are pulled back with 4-space indentation. Both are valid Markdown and render identically.

**Impact**: None (rendering is identical).

## Dash-Style Lists

**Status**: API limitation

The Google Docs API cannot create dash-style (`glyphSymbol: "-"`) lists. Markdown dash lists (`- item`) are pushed as standard bullet points (`•`). On pull, they convert back to dash syntax.

## Supported Callout Types

The following callout types are supported for bidirectional conversion:

| Type | Symbol | Color |
|------|--------|-------|
| `<note>` | ✎ | Blue (#02A4F1) |
| `<info>` | ℹ | Yellow (#E7AE1D) |
| `<question>` | ? | Pink (#F459F4) |
| `<warning>` | ⚠ | Red (#FF1744) |
| `<jarvis>` | 🤖 | Purple (#6A5ACD) |
| `<tip>` | 💡 | Green (#4CAF50) |

Unsupported HTML tags are silently dropped during conversion.
