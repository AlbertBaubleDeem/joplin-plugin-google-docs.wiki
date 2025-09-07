## Google Docs code formatting – research and proposed mappings

### Summary
- Inline code: Google Docs has no explicit inline code element. Use TextStyle to emulate (monospace font + color).
- Code blocks: No documented “insert code block” API. Emulate with ParagraphStyle (monospace + background shading + optional border) or a 1-cell table. Syntax highlighting requires our own tokenizer.

### Relevant API capabilities
- TextStyle (inline): bold, italic, underline, strikethrough, foregroundColor, backgroundColor, fontSize, weightedFontFamily, link, baselineOffset.
  - Reference: `documents#TextStyle` (`https://developers.google.com/docs/api/reference/rest/v1/documents#TextStyle`)
- ParagraphStyle (block): namedStyleType, indentStart, spaceAbove/Below, spacingMode, alignment, border* (between/left/right/top/bottom), shading.
  - Reference: `documents#ParagraphStyle` (`https://developers.google.com/docs/api/reference/rest/v1/documents#ParagraphStyle`)
- Requests: `UpdateTextStyleRequest`, `UpdateParagraphStyleRequest`, `InsertTextRequest`, etc.
  - Reference: `documents.batchUpdate` Requests (`https://developers.google.com/docs/api/reference/rest/v1/documents/request`)

### Proposed mappings (MD ↔ Docs)

- Inline code (MD: `\`code\``)
  - Docs push: UpdateTextStyle over the run(s) with:
    - weightedFontFamily: { fontFamily: "Roboto Mono" } (or "Courier New")
    - foregroundColor: dark green, e.g. RGB(24,128,56) ≈ `#188038` (configurable)
  - Docs pull: If a run is fully monospace AND color≈configured, render backticks around its text. (Heuristic; configurable tolerance.)

- Code blocks (MD: fenced ```lang)
  - Docs push (emulation options):
    - Option A (ParagraphStyle): set for each paragraph in block:
      - weightedFontFamily monospace
      - ParagraphStyle.shading to light gray (`#F5F5F5`)
      - Optional left border (ParagraphBorder) for visual affordance
    - Option B (Table): insert a 1x1 Table; set cell background; set monospace for its text
  - Docs pull: Detect contiguous paragraphs with monospace + shading OR a 1x1 table section; convert to fenced code block. If a language label line is present (e.g. inserted as the first line or stored in an appProperty), map to ```lang.
  - Syntax highlighting: Not provided by Docs API automatically. To highlight, we’d have to tokenize and apply UpdateTextStyle per token. Out of scope for baseline.

### Constraints and notes
- There is no official InsertCodeBlockRequest in the public Docs API spec as of now. The “Code block” UI feature is a building block with no documented batchUpdate request; emulation via ParagraphStyle is recommended.
- Monospace detection on pull should be conservative to avoid false positives (e.g., user using monospace for other reasons). Use both font family AND color heuristic.
- Tabs support: mappings apply within specific tab ranges using Location.tabId.

### Experiment: programmatically triggering a UI code block
- Hypothesis: inserting backticks and a newline (``` + Enter) might trigger Docs’ UI code block behavior.
- Method: via batchUpdate we appended exactly three backticks, then a newline and code text (`console.log(42);`) at the end of the tab.
- Result: Docs rendered the literal backticks and text; no code block UI element was created. Subsequent typing remains normal paragraphs.
- Conclusion: the UI gesture for creating a code block is not reproduced by batchUpdate text insertion; the building block is not accessible via the public API. We must emulate code blocks via ParagraphStyle (monospace + shading/border) or a table.

### Working recipe (tested): ParagraphStyle code block emulation
- Detection: Parse fenced Markdown blocks (```lang). Do not insert the backtick lines themselves; treat the content lines as code paragraphs.
- Write sequence:
  1. Insert plain text for the whole tab.
  2. For each code paragraph range, send `updateParagraphStyle` with:
     - `paragraphStyle.shading.backgroundColor` set to light gray (e.g., RGB 0.96/0.96/0.96).
     - `paragraphStyle.borderLeft` as a complete object:
       - `width: { magnitude: 1, unit: 'PT' }`
       - `padding: { magnitude: 6, unit: 'PT' }`
       - `color: { color: { rgbColor: { red: 0.8, green: 0.8, blue: 0.8 } } }`
       - `dashStyle: 'SOLID'`
     - `fields: 'shading,borderLeft'` (request the whole border object; avoid subfield masks)
  3. For the same ranges, send `updateTextStyle` with:
     - `textStyle.weightedFontFamily: { fontFamily: 'Roboto Mono' }`
     - `fields: 'weightedFontFamily'`

This renders a visually solid code block per paragraph: full-width light gray shading, a subtle left border, and monospace font.

### Errors encountered and resolutions
- Error: “Unsupported dimension unit: UNIT_UNSPECIFIED” on `updateParagraphStyle`
  - Cause: Border dimensions without explicit units (or incomplete border object on some docs state).
  - Fix: Provide PT units for all dimensional subfields we set (e.g., `width`, `padding`).

- Error: “Unallowed field: cannot request subfield of borderLeft”
  - Cause: Field mask attempted subfields like `borderLeft.width`/`borderLeft.color`.
  - Fix: Request `borderLeft` as a whole in the field mask and include the full `borderLeft` object in the payload. Use `fields: 'shading,borderLeft'`.

### Pull-side heuristic (code blocks)
- Detect contiguous paragraphs where BOTH:
  - Paragraph has shading OR a left border (preferred heuristic: shading present), and
  - Text runs are monospace (e.g., `Roboto Mono`).
- Convert each contiguous group to a fenced Markdown block, preserving any first-line language tag if we record it.

### Test plan (google-api-tests)
- Inline code:
  - Push: backticked segments → monospace + color (TextStyle)
  - Pull: monospace+color segments → backticks
- Code blocks:
  - Push: fenced blocks → ParagraphStyle shading + monospace (Option A)
  - Pull: shaded+monospace block → fenced code

### Configuration (user-editable)
- `config/md-mapping.json` additions:
  - inline.code: { marker: "`", textStyle: { weightedFontFamily: "Roboto Mono", color: "#188038" } }
  - block.code: { style: "paragraph", shading: "#F5F5F5", borderLeft: true }
  - pullHeuristics.codeRun: { requireMonospace: true, requireColor: true }


