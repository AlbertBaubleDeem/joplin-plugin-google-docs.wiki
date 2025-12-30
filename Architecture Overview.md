## Joplin Architecture Overview and Plugin Integration

This document summarizes the high-level architecture of Joplin and highlights the integration points relevant to a Google Drive ⇄ Google Docs sync plugin.

### High-Level Application Architecture

```mermaid
flowchart LR
    subgraph Clients
        D["Desktop (Electron + React)"]
        M["Mobile (React Native)"]
        C[CLI]
    end

    subgraph Shared Backend
        Svc["Services <br> (search, plugins, synchronizer)"]
        Model["Models <br>(Notes, Folders, Tags, Resources)"]
        DB[Local SQLite]
        Cfg[Configuration settings.json]
    end

    D --> Svc
    M --> Svc
    C --> Svc

    Svc --> Model
    Model --> DB
    Svc --> Cfg

    subgraph Sync Targets
        JS[Joplin Server]
        NC[Nextcloud]
        WD[WebDAV]
        DBX[Dropbox]
        O1D[OneDrive]
        S3[Amazon S3]
    end

    Svc -->|Synchronizer| Sync[Sync Layer]
    Sync --> JS
    Sync --> NC
    Sync --> WD
    Sync --> DBX
    Sync --> O1D
    Sync --> S3
```

Key references:
- `readme/dev/spec/architecture.md`
- `packages/lib/Synchronizer.ts`
- `packages/lib/models/` (e.g., `Note.ts`, `Folder.ts`, `Resource.ts`, `BaseItem.ts`)

### Synchronization Flow (Core Joplin)

```mermaid
sequenceDiagram
    participant App as Client App
    participant Sync as Synchronizer
    participant Driver as File API Driver
    participant Target as Sync Target

    App->>Sync: start()
    Note over Sync: 1) Upload changes
    Sync->>Driver: put/stat/get (serialize items)
    Driver->>Target: Create/Update files

    Note over Sync: 2) Delete remote
    Sync->>Driver: delete paths for locally deleted items
    Driver->>Target: Delete files

    Note over Sync: 3) Delta (download)
    Sync->>Driver: delta() / list + compare
    Driver->>Target: List changes / fetch content
    Sync->>App: Apply Create/Update/Delete locally
```

Implementation notes:
- Synchronizer orchestrates three phases: update_remote, delete_remote, delta.
- Drivers live in `packages/lib/file-api-driver-*.{ts,js}` and adapt to each target (Joplin Server, WebDAV, etc.).
- Items are modeled via `BaseItem` and concrete models; sync metadata tracked in `sync_items` table.

**Plugin Sync Approach:**

The Google Docs plugin uses a similar architecture with two key mechanisms:

1. **Delta sync** via Google Drive Changes API - cursor-based change detection (like Joplin Server's `/delta` endpoint), using `pageToken` to efficiently fetch only changed files since last sync.

2. **Optimistic concurrency** via Docs API - uses `writeControl.requiredRevisionId` on writes to detect conflicts (analogous to Joplin's `updated_time` comparison).

See [[GDocs Sync Design]] for detailed flows and terminology.

### Plugin System Architecture (Desktop/Mobile)

```mermaid
flowchart LR
    PS[Plugin Script] --> SP[Sandbox Proxy]
    SP --> PH[Plugin Host]
    PH --> PServ[Plugin Service]
    PServ --> PR[Plugin Runner]
    PH --> API[Plugin API]
    API --> Core[Joplin Core Services & Models]
```

Highlights for plugins:
- Runs in a separate process (desktop) or isolated contexts (mobile) via runners.
- Communication via IPC; callbacks are proxied by the sandbox.
- Access to: `joplin.data` (CRUD notes), `joplin.workspace`, `joplin.commands`, dialogs, settings, etc.
  - Docs: `readme/dev/spec/plugins.md` and online plugin API refs.

### Entities and Data Model (Selected)

```mermaid
classDiagram
    class BaseModel
    class BaseItem
    BaseItem --|> BaseModel
    class Note {
      id: string
      title: string
      body: string (Markdown)
      updated_time: number
      ...
    }
    class Folder { id: string; title: string; ... }
    class Tag { id: string; title: string; ... }
    class Resource { id: string; size: number; ... }
    BaseItem <|-- Note
    BaseItem <|-- Folder
    BaseItem <|-- Tag
    BaseItem <|-- Resource
```

Files of interest:
- `packages/lib/models/Note.ts`, `Folder.ts`, `Tag.ts`, `Resource.ts`, `BaseItem.ts`
- `packages/lib/JoplinDatabase.ts` (SQLite handling)

### Proposed High-Level Flow for Google Drive ⇄ Google Docs Plugin

```mermaid
flowchart TD
    subgraph Joplin
      P[Plugin]
      JD[joplin.data API]
    end

    subgraph Google
      OA[OAuth2]
      GDAPI[Google Drive API]
      DocsAPI[Google Docs API]
    end

    P --> JD
    P --> OA
    OA --> GDAPI
    OA --> DocsAPI

    JD -->|"Fetch notes (MD)"| P
    P -->|MD→GD format| DocsAPI
    DocsAPI -->|create/update Docs| GDAPI

    GDAPI -->|changes/listen| P
    P -->|fetch Doc content| DocsAPI
    DocsAPI -->|Doc→MD| P
    P -->|update notes| JD
```

Notes:
- Maintain mapping between Joplin note IDs and Google file IDs in plugin storage.
- Use Drive Changes API or polling to detect remote edits.
- Conflict policy to be defined (e.g., last-writer-wins, manual review, or 2-way merge for Markdown).

### Key References
- Architecture: `readme/dev/spec/architecture.md`
- Synchronization: `readme/dev/spec/sync.md`, `packages/lib/Synchronizer.ts`
- Delta on server: `readme/dev/spec/server_delta_sync.md`
- Plugin architecture: `readme/dev/spec/plugins.md`

