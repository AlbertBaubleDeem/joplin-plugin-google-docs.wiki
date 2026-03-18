# Table Roundtrip Implementation

Documentation of Google Docs Table API behaviour and edge cases, for implementing GFM markdown table roundtrip (MD → Docs → MD).

**See also:** [Known Issues](Known-Issues) for roundtrip limitations. Table roundtrip is **implemented**: Markdown tables push to Google Docs (InsertTable + cell fill) and pull back with multiline cells represented as `<br>` in Markdown and `\n` in Docs/IR.

---

## API summary

### Inserting a table

- Use **InsertTableRequest**: `rows`, `columns`, `endOfSegmentLocation: { segmentId: '', tabId }`.
- **No response:** The API does not return table or cell indices in the batchUpdate reply. You must **re-fetch the document** (`documents.get` with `includeTabsContent: true`) to get the new table structure and cell indices.
- Reference: [Working with tables](https://developers.google.com/workspace/docs/api/how-tos/tables).

### Reading table structure

- Walk `body.content` (or tab’s `documentTab.body.content`). For each element, if `element.table` exists:
  - `table.tableRows[]` → `tableCells[]` → each **TableCell** has `content[]` (array of **StructuralElement**).
  - **Important:** `startIndex` and `endIndex` are on the **StructuralElement** (`cell.content[0]`), **not** on `cell.content[0].paragraph`. Use `firstContent = cell.content[0]`, then `firstContent.startIndex` / `firstContent.endIndex`. Fallback: **TableCell** itself has `startIndex`/`endIndex` if nested content omits them.

### Inserting text into cells

- Use **InsertTextRequest** with `location: { index, tabId }`.
- **Index must be inside paragraph bounds.** For an empty cell, the paragraph often spans a single character (e.g. newline). Use the paragraph’s **startIndex** as the insert index (do not use `startIndex + 1`, or the index can fall outside the paragraph and the API returns “insertion index must be inside the bounds of an existing paragraph”).
- **Insert order:** Each insert shifts all subsequent indices. Always insert in **reverse order by index** (highest index first) so that earlier inserts do not invalidate later indices. When filling multiple tables, fill the last table first, then the one before it, etc.

### Cell text with newlines

- Inserting `"line1\nline2"` into a cell can result in **two paragraphs** inside the cell (Docs splits on `\n`). When reading, iterate **all** `cell.content[]` elements, extract text from each paragraph, and join with `\n` to reconstruct the cell value.

---

## Edge cases verified

Tests are in `google-api-tests/scripts/`:

| Test | Description |
|------|-------------|
| **testTableRoundtrip.js** | Single flow: insert 2×2 table, re-fetch, fill first row with A1/B1, re-fetch and verify. |
| **testTableApiEdgeCases.js** | Ten scenarios (run on a clean doc; script clears tab between tests). |

### testTableApiEdgeCases.js coverage

1. **1×1 table** – Single cell, fill and verify.
2. **1×3 table** – One row, three columns (A, B, C).
3. **3×1 table** – Three rows, one column (1, 2, 3).
4. **2×2 all cells** – All four cells filled (A1, B1, A2, B2).
5. **3×4 partial fill** – Row 0 and row 2 filled; row 1 left empty.
6. **Special characters** – Pipe in cell (`a|b`) and Unicode (`café`).
7. **Long text** – 500 characters in one cell.
8. **Multiple tables** – Two tables; fill both in reverse index order (second table first, then first).
9. **Table after existing content** – Paragraph text, then table; fill table and verify.
10. **Newline in cell** – `"line1\nline2"`; read back as two paragraphs joined with `\n`.

All ten pass. Run:

```bash
cd google-api-tests
npm run testTableEdgeCases -- <documentId> <tabId>
```

Use an empty or dedicated test document; the script clears the tab at the start and between tests.

---

## Roundtrip plan

The implementation plan for full table roundtrip (MD ↔ IR ↔ Google Docs):

- **Plan file (Cursor):** `~/.cursor/plans/roundtrip_table_support_6526832e.plan.md` — IR extension (`TableBlock`, `DocBlock`), md-to-ir (marked `table` token), ir-to-md (GFM output), docs-to-ir (read `element.table`), ir-to-docs (placeholders + table ranges), and push flow (InsertTable + re-fetch + insertText per cell).
- **Branch:** `feature/roundtrip-tables`; worktree: `joplin-plugin-google-docs-tables`. Phase A and push-path integration are implemented (InsertTable + re-fetch + insertText per cell in `pushNote`).

---

## Manual verification (full roundtrip)

To confirm MD → Docs → MD with tables:

1. **In the tables worktree** (`joplin-plugin-google-docs-tables`), build and load the plugin in Joplin (or use your usual dev setup).
2. **Create a note** whose body contains a GFM table, e.g.:
   ```markdown
   # Test table

   | Col A | Col B |
   | --- | --- |
   | one | two |
   | three | four |
   ```
3. **Bind the note** to a Google Doc (e.g. “Create new Doc” or bind to an existing one).
4. **Push** (Google Docs Sync: Push or sync).
5. **Open the Doc** and confirm the table and cell text appear correctly.
6. **Pull** (or sync so the note is updated from Docs).
7. **Compare** the note body after pull with the original markdown; the table should roundtrip (GFM table in, GFM table out).

The **converter roundtrip** (MD → IR → MD only) can be verified without Joplin:  
`cd plugin && npx tsx src/tests/converter-roundtrip.test.ts` (includes a table test case).

---

## API checks (google-api-tests)

To confirm Docs API behaviour with a real doc and credentials:

```bash
cd google-api-tests
npm run testTableRoundtrip -- <documentId> <tabId>
npm run testTableEdgeCases -- <documentId> <tabId>
```

Example (replace with your doc and tab):  
`npm run testTableRoundtrip -- 111GY6BuGO8AZe0TFIPGmuGANi_0Jf3q17Arj9XRBuqg t.0`

Both scripts have been run successfully against a live doc; all 10 edge-case scenarios pass.
