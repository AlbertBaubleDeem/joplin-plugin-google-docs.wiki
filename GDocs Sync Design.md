## Google Docs/Drive Sync Design for Joplin

This doc captures concrete API choices for robust sync: change detection, optimistic locking, metadata mapping, ownership/permission handling, and structure options.

### Terminology: Delta Sync vs Optimistic Concurrency

These are **orthogonal concepts** that work together in this plugin:

| Concept | Purpose | Implementation |
|---------|---------|----------------|
| **Delta sync** | Efficiency: only process changed items | Drive Changes API (`pageToken`), `lastSyncTs`, `revisionId` comparison |
| **Optimistic concurrency** | Safety: detect conflicts on write | `writeControl.requiredRevisionId` on `batchUpdate` |

- **Delta sync** answers "WHAT to sync" - it efficiently identifies which items have changed since the last sync, avoiding full scans.
- **Optimistic concurrency** answers "HOW to safely write" - it detects when a document was modified by another client during your edit session.

Both mechanisms are complementary:
1. Delta sync finds changed documents efficiently
2. For each change, the plugin decides push vs pull based on timestamps and revision IDs
3. When pushing, optimistic concurrency ensures we don't overwrite concurrent edits

**Comparison to Joplin Core Sync:**

| Aspect | Joplin Core | This Plugin |
|--------|-------------|-------------|
| Delta mechanism | `sync_time` per item, `itemsThatNeedSync()` | Drive Changes API (cursor-based) |
| Conflict detection | Compare `updated_time` | `writeControl.requiredRevisionId` |
| Event model | File-based (create/update/delete) | Cursor + revision comparison |

```mermaid
sequenceDiagram
    participant Plugin
    participant Drive
    participant Docs
    
    Note over Plugin,Drive: DELTA SYNC (what changed)
    Plugin->>Drive: changes.list(pageToken)
    Drive-->>Plugin: Changed files only
    Plugin->>Plugin: Compare lastSyncTs, revisionId
    Plugin->>Plugin: Decide: push or pull?
    
    Note over Plugin,Docs: OPTIMISTIC CONCURRENCY (safe write)
    Plugin->>Docs: documents.get() -> revisionId
    Plugin->>Docs: batchUpdate(requiredRevisionId)
    alt Revision matches
        Docs-->>Plugin: Success, new revisionId
    else Revision mismatch
        Docs-->>Plugin: Precondition failed!
        Plugin->>Plugin: Resolve conflict
    end
```

### IDs, Mapping, and Metadata
- Use Drive `fileId` as the stable identifier; it persists across rename and move.
- Store mapping and sync state in Drive `appProperties` (key/value, private to the app):
  - `joplinNoteId`: Joplin note ID
  - `joplinNotebookId`: optional
  - `lastSyncTs`: ISO string of last successful sync
  - `lastKnownRevisionId`: Docs `revisionId` observed at last sync
- Also mirror minimal state in the plugin’s local store for fast lookups and conflict dialogs.

### Concurrency and Conflicts
- Docs API: use `writeControl.requiredRevisionId` on `documents.batchUpdate` to enforce optimistic concurrency. If revision changed, the API returns 409-like error; handle as conflict.
- When pulling changes, compare current `documents.revisionId` with stored `lastKnownRevisionId`.
- Conflict policy:
  - If both sides changed since last sync, prompt user or create a “conflict copy” in Joplin.
  - For auto mode, prefer “last writer wins” with backup.

### Change Detection (Drive)
- On startup, call `changes.getStartPageToken()` then poll `changes.list(pageToken)` to get incremental changes. Track `removed` and `fileId`.
- For desktop plugin (no public HTTPS), prefer polling over `files.watch` push notifications.
- Filter by a designated Drive folder (parent) or by `appProperties` presence to scope results.

```mermaid
sequenceDiagram
    participant J as Joplin Plugin
    participant Dr as Drive API
    J->>Dr: getStartPageToken()
    loop every N seconds
        J->>Dr: changes.list(pageToken)
        Dr-->>J: changes[] (fileId, removed, time)
        J->>J: lookup mapping (noteId)
        alt removed==true
            J->>J: mark as lost access / deleted
        else changed
            J->>Docs: documents.get(fileId)
            Docs-->>J: body, revisionId
            J->>J: compare with lastKnownRevisionId
            J->>J: convert Doc→MD and update note
            J->>Dr: update appProperties.lastSyncTs
        end
        J->>Dr: store new pageToken
    end
```

### Ownership and Permission Loss
- Drive `changes.list` returns entries where `removed=true` when you lose access (ownership transfer or permission revoked). Treat as:
  - Stop pushing updates for that mapping
  - Surface a clear error in Joplin (“Access lost for file …”) and allow user to re-link
  - Keep local note intact and optionally duplicate a new Doc under user’s Drive if desired

### Triggering Sync While Joplin Runs
- Poll Drive changes in the background at an interval (e.g., 30–60s, exponential backoff on errors).
- Also trigger after local edits: when a note is saved in Joplin, schedule an immediate push.

### Timestamp Strategy
- Do not modify system `modifiedTime`. Instead record plugin times in `appProperties.lastSyncTs` and in local store. Use Drive `modifiedTime` for heuristics only.

### File Moves and Renames
- Drive `fileId` is stable across moves/renames. Mapping remains valid. Optional: mirror Joplin notebook/folder structure using Drive folders; moving the Doc won’t break mapping.

### Notebook/Note Structure Options
- Tabs in Google Docs are not currently exposed via the Docs API for programmatic creation/management. Avoid relying on tabs.
- Recommended:
  - Option A: One Doc per note; one Drive folder per Joplin notebook.
  - Option B: One Doc per notebook; each note as a H1 section with a generated Table of Contents. Maintain per-note anchors.

```mermaid
flowchart LR
    subgraph "Option A (Preferred)"
      NB[Drive Folder = Notebook]
      NB --> D1[Doc = Note 1]
      NB --> D2[Doc = Note 2]
    end

    subgraph Option B
      D[Doc = Notebook]
      D --> H1[H1 = Note A]
      D --> H2[H1 = Note B]
    end
```

### Using Google Docs Tabs for Notes (exploration)
- The Docs API exposes tabs in the Document resource and allows reading content per tab and targeting requests at a specific tab.
  - Read: `documents.get(includeTabsContent=true)` returns `document.tabs` with a tree of `Tab` → `DocumentTab` content. Traverse `tab.childTabs` to visit all tabs. Target tab content via `tab.documentTab` (e.g., `body`, `headers`). See “Work with tabs” guide [link].
  - Write: Most `documents.batchUpdate` requests accept a tab context. For text ops (e.g., `InsertTextRequest`), set `Location.tabId` to the desired tab. Some requests default to all tabs (e.g., `ReplaceAllTextRequest`). See guide examples [link].
  - Internal links: Use `link.tabId` and `link.bookmark`/`link.heading` objects for robust in-doc navigation across tabs. See guide [link].

- Mapping additions:
  - Store `tabId` alongside `fileId` in Drive `appProperties` and local map: `{ joplinNoteId, fileId, tabId, lastKnownRevisionId, lastSyncTs }`.
  - Identify tabs by stable `tabId`; titles can change.

- Sync implications (tabs live inside one doc):
  - Drive changes are file-level; any tab change updates the document’s `modifiedTime` and `revisionId`. You’ll detect “the doc changed” but must inspect the target tab to decide if your note changed.
  - Use Docs optimistic concurrency per document via `writeControl.requiredRevisionId`. If another tab changed between read and write, the write may fail. Strategy:
    - On precondition failure, reload with latest `documents.get(includeTabsContent=true)`. If the target tab’s content is unchanged vs your last read, retry with the new `revisionId`; otherwise raise a conflict for that note.

- CRUD flows with tabs
```mermaid
sequenceDiagram
    participant J as Joplin Plugin
    participant Dr as Drive API
    participant Dc as Docs API

    Note over J: Create or link note→tab
    J->>Dc: documents.get(fileId, includeTabsContent=true)
    Dc-->>J: doc.tabs tree
    alt tab exists (match tabId in mapping)
        J->>J: proceed
    else create tab
        Note over J: If API provides tab-create request, call it; else fallback to Option A/B
    end

    Note over J: Push update (MD→Docs ops)
    J->>Dc: documents.get(fileId) → revisionId
    J->>Dc: batchUpdate(requests targeting Location.tabId, writeControl.requiredRevisionId)
    alt precondition failed
        Dc-->>J: revision mismatch
        J->>Dc: documents.get(includeTabsContent=true)
        J->>J: compare target tab content
        alt unchanged
            J->>Dc: retry batchUpdate with new revisionId
        else changed
            J->>J: surface conflict for that note
        end
    else success
        Dc-->>J: new revisionId
        J->>Dr: files.update(appProperties.lastKnownRevisionId/lastSyncTs)
    end
```

- Limitations and considerations:
  - Creation/rename of tabs: The tabs guide documents targeting and reading tabs; confirm the specific request to create/rename tabs in the Requests reference before relying on programmatic tab creation. If unavailable, fallback to Option A or B.
  - Scale: Very large notebooks (hundreds of notes) in a single Doc may impact performance. Prefer Option A beyond a threshold; or shard across multiple Docs.
  - Nested notebooks: Tabs support `childTabs`. You could map nested notebooks to child tabs, but Joplin notes are not hierarchical; keep notes as leaf tabs only.

References:
- Google Docs API – Work with tabs: [Work with tabs](https://developers.google.com/workspace/docs/api/how-tos/tabs)

### Push Flow (Joplin → Docs)
```mermaid
sequenceDiagram
    participant J as Joplin Plugin
    participant JD as joplin.data
    participant Dr as Drive API
    participant Dc as Docs API

    J->>JD: get note body (MD)
    J->>J: convert MD→Docs requests
    J->>Dr: files.get(fileId, fields=appProperties)
    J->>Dc: documents.get(fileId)
    Dc-->>J: revisionId
    J->>Dc: documents.batchUpdate(writeControl.requiredRevisionId)
    alt precondition failed
        Dc-->>J: error (rev mismatch)
        J->>J: resolve conflict
    else success
        Dc-->>J: new revisionId
        J->>Dr: files.update(appProperties: {lastSyncTs, lastKnownRevisionId})
    end
```

### Pull Flow (Docs → Joplin)
```mermaid
sequenceDiagram
    J->>Dr: changes.list(pageToken)
    Dr-->>J: changes (fileId, removed)
    alt removed
        J->>J: mark mapping as access lost
    else changed
        J->>Dc: documents.get(fileId)
        Dc-->>J: content + revisionId
        J->>J: convert Docs→MD
        J->>JD: update note body
        J->>Dr: update appProperties.lastSyncTs & lastKnownRevisionId
    end
```

### Required Scopes (minimum)
- Drive: `https://www.googleapis.com/auth/drive.file` (app-created or opened-by-user files)
- Docs: `https://www.googleapis.com/auth/documents`

### Open Questions / Decisions
- Conflict policy defaults and UX
- Option A vs Option B structure; migration if switching later
- Handling embedded resources (images/attachments) mapping between Joplin and Drive

### References
- Docs API optimistic concurrency: `documents.batchUpdate.writeControl.requiredRevisionId`
- Docs `revisionId`: `documents.get`
- Drive `appProperties`: Drive v3 Files resource
- Drive Changes API: `changes.getStartPageToken`, `changes.list`, `removed`
- Drive `files.watch` requires public webhook endpoint; prefer polling for desktop plugins
- Drive fileId stability: renames/moves do not change `fileId`
- Google Docs tabs: not available via Docs API programmatically at this time


