# Formatting Proposals

Ideas and proposals for improving markdown/Google Docs formatting synchronization.

---

## 1. Newline Preservation via Paragraph Spacing

**Status:** Shelved  
**Priority:** Low

### Problem

Markdown has multiple valid spacing patterns around images and code blocks that currently converge to a single pattern after push/pull roundtrip:

```markdown
# Adjacent (no blank line)
Some text
![img](:/id)

# Separated (blank line)
Some text

![img](:/id)
```

### Proposed Solution

Use Google Docs `spaceAbove`/`spaceBelow` paragraph properties to encode original spacing:
- `spaceAbove: 0` = element was adjacent to previous (single newline in markdown)
- `spaceAbove: default` = element was separated (double newline in markdown)

### Why Shelved

Current solution (self-delimiting elements join with single newlines) handles the common case well. The full implementation would require significant changes across the converter stack for marginal benefit.

---

## 2. Subtitle Detection with Underscore Distinction

**Status:** Feature Request  
**Priority:** Medium

### Problem

Currently, both `*italic*` and `_italic_` are treated identically by the markdown parser (marked.js). Both produce `em` tokens, and if an italic paragraph follows the title, it becomes a Google Docs "Subtitle" style.

The user expects only underscore-style italic (`_subtitle_`) to trigger subtitle detection, not asterisk-style (`*emphasis*`).

### Current Behavior

```markdown
# My Title
*This becomes subtitle*  ← User expects this to stay as italic paragraph
```

### Proposed Solution

Pre-process markdown before passing to the parser:
1. Detect underscore-style italic patterns (`_text_`)
2. Mark them with a special token or flag
3. Only apply subtitle conversion when this flag is present

### Complexity

Medium - requires modifying the markdown-to-IR pipeline to distinguish between italic syntaxes that the parser treats identically.

---

## 3. Internal Link Preservation via Footnotes

**Status:** Feature Request  
**Priority:** Medium

### Problem

Joplin internal links use the syntax `[Note Title](:/resourceId)`. When pushed to Google Docs, these links are currently converted to plain text, losing the link information:

```markdown
See [My Other Note](:/abc123def456)  →  "See My Other Note" (link lost)
```

On pull, the link cannot be reconstructed.

### Proposed Solution

Use Google Docs footnotes to preserve internal link information:

| In Joplin | In Google Docs | On Pull |
|-----------|---------------|---------|
| `[My Note](:/abc123)` | `My Note¹` | `[My Note](:/abc123)` |

Where footnote ¹ contains: `joplin://abc123`

### Implementation

**Push (MD → Docs):**
1. Detect internal links (`:/` prefix in href)
2. Insert text with footnote reference using `CreateFootnoteRequest`
3. Populate footnote content with `joplin://{resourceId}`

**Pull (Docs → MD):**
1. Detect footnote references in document
2. Check if footnote content starts with `joplin://`
3. Reconstruct markdown link syntax

### Complexity

Medium-High - requires implementing footnote creation and parsing in both directions.

---

## 4. Code Block Language Specifier Preservation

**Status:** Known Limitation  
**Priority:** Low

### Problem

Markdown code blocks can specify a language for syntax highlighting:

```markdown
\`\`\`javascript
const x = 1;
\`\`\`
```

When pushed to Google Docs, the code block is rendered with monospace font and shading, but Google Docs has no native concept of "code block language". On pull, the language specifier is lost:

```markdown
\`\`\`
const x = 1;
\`\`\`
```

### Possible Solutions

1. **First-line comment**: Store language as a comment in the first line:
   ```
   // lang: javascript
   const x = 1;
   ```
   Pros: Simple. Cons: Pollutes code content.

2. **Hidden text**: Use zero-width characters or hidden formatting.
   Pros: Invisible. Cons: May be stripped by Google Docs.

3. **Document property**: Store a mapping in document metadata.
   Pros: Clean. Cons: Complex to implement.

### Why Low Priority

Most users don't rely on syntax highlighting in Google Docs. The code content itself is preserved correctly; only the language hint is lost.

---

## 5. Native Google Docs List Formatting

**Status:** Feature Request  
**Priority:** Low

### Problem

Markdown lists are currently converted to plain text with dash/number prefixes:
```
- Item 1
- Item 2
```

They don't use native Google Docs list formatting, which would look better and enable proper indentation.

### Proposed Solution

Use Google Docs `CreateParagraphBulletsRequest` to create native bullet/numbered lists.

### Why Low Priority

Current text-based approach roundtrips reliably. Native lists may introduce edge cases with formatting preservation.

---

