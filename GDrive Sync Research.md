## Joplin ⇄ Google Drive/Docs Sync Research (High-Level)

This document evaluates approaches for syncing Joplin notes with Google Drive as Google Docs, including Pandoc vs Google Docs API trade-offs, and proposes high-level flows.

### Goals
- Export Joplin notes (Markdown) to Google Docs and keep them synced.
- Import Google Docs changes back to Joplin (Markdown), on demand or periodically.

### Options for Conversion

- Pandoc-based pipeline (MD → DOCX → Google Doc via Drive import; and reverse):
  - Pros: Mature MD↔DOCX conversion, customizable templates; can reuse existing `joplin-plugin-md2docx` plugin ideas.
  - Cons: Requires Pandoc installation; DOCX→Google Doc import/export may lose semantics; extra hops increase complexity.

- Google Docs API native content (MD → Docs Structure Ops; Docs → MD):
  - Pros: First-class Google Docs fidelity; fewer lossy conversions.
  - Cons: Implementing robust MD↔Docs structure mapping is non-trivial; API quotas and OAuth handling required.

### High-Level Workflows

1) Direct Docs API authoring (preferred for fidelity)
```mermaid
flowchart TD
    subgraph Joplin
        P[Plugin]
        JD[joplin.data]
        Store["Plugin Storage<br>(noteId↔fileId map, etags)"]
    end
    subgraph Google
        OA[OAuth 2.0]
        Drive[Drive API]
        Docs[Docs API]
    end

    P --> OA
    P --> JD
    P --> Store
    OA --> Drive
    OA --> Docs

    JD -->|"read notes (MD)"| P
    P -->|MD→Docs ops| Docs
    Docs -->|create/update Doc| Drive
    Drive -->|return fileId/etag| P
    P -->|persist mapping| Store

    Drive -->|changes/poll| P
    P -->|fetch Doc| Docs
    Docs -->|Doc→MD| P
    P -->|update note| JD
```

2) Pandoc + Drive import/export (simpler to start)
```mermaid
flowchart TD
    JD[joplin.data] --> P[Plugin]
    P --> Pandoc[Pandoc CLI]
    Pandoc --> DOCX[(.docx)]
    DOCX --> Drive[Drive API import<br> as Google Doc]
    Drive -->|fileId map| P
    Drive -->|export Doc as DOCX| P
    P --> Pandoc
    Pandoc --> MD[(.md)]
    MD --> JD
```

### Sync Strategy Considerations
- Mapping: Maintain `noteId ↔ fileId` and last known timestamps/etags.
- Conflict resolution: User-driven prompt; last-writer-wins; or merge for MD body.
- Scope: Single folder in Drive for all synced notes to simplify listing and permissions.
- Changes detection: Drive Changes API (preferred) or periodic polling by modifiedTime.

### Joplin Integration Points
- Use `joplin.data` to read/write notes, resources, and metadata.
- Persist plugin settings (OAuth tokens, Drive folder ID) and mapping using `joplin.settings` and `joplin.data.storage` (or plugin settings storage).
- UI: commands, toolbar buttons, dialogs for connect, sync now, resolve conflicts.

### References
- Joplin
  - Architecture: `readme/dev/spec/architecture.md`
  - Sync internals: `readme/dev/spec/sync.md`, `packages/lib/Synchronizer.ts`
  - Plugin system: `readme/dev/spec/plugins.md`
  - REST Data API: `https://joplinapp.org/help/api/references/rest_api/`
- Google
  - Drive API: `https://developers.google.com/drive`
  - Drive v3 import/export MIME types: `https://developers.google.com/drive/api/guides/ref-export-formats`
  - Docs API: `https://developers.google.com/docs/api`
  - OAuth 2.0: `https://developers.google.com/identity/protocols/oauth2`
- Pandoc
  - Documentation: `https://pandoc.org/`

### Recommendation
- Start with Direct Docs API authoring if feasible for highest fidelity and simpler roundtrip.
- If rapid prototype needed or offline conversion is a must, begin with Pandoc pipeline, then iterate toward Docs API native structure.


