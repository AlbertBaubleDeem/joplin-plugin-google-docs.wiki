# Provider-Agnostic Architecture (January 2026)

This document describes the refactored plugin architecture that enables support for multiple document providers (Google Docs, DOCX export, and future backends).

## Goals

1. **Code deduplication** – Consolidate repeated patterns across commands
2. **Provider-agnostic design** – Abstract cloud operations so DOCX (and others) can be added later
3. **Preserve stability** – Keep `runtime/index.js` thin and `google-api-tests/` as sandbox

## Design Principles

- **Cloud sync centric, not Google-centric** – The architecture supports multiple backends
- **Deduplication first, then extensibility** – Consolidate code while introducing abstractions
- **Test APIs in sandbox first** – Use `google-api-tests/` to validate API behavior before implementation

## Directory Structure

```
plugin/src/
├── commands/           # Thin orchestration (uses services + providers)
│   ├── pushNote.ts
│   ├── pullNote.ts
│   ├── createFromNote.ts
│   ├── exportNotebook.ts
│   ├── bindNote.ts
│   ├── unbindNote.ts
│   ├── toggleDebug.ts
│   └── ...
├── services/           # Shared utilities
│   ├── SyncContext.ts       # Auth + API client consolidation
│   ├── SyncFolderManager.ts # Sync folder resolution/creation
│   ├── NoteOperations.ts    # Common Joplin note helpers
│   ├── batchOperations.ts   # Multi-note push/pull/unbind
│   ├── backgroundPoller.ts  # Interval-based auto-sync
│   ├── styledDialogs.ts     # Theme-aware dialog helpers
│   ├── settings.ts          # Plugin settings management
│   └── auth.ts              # OAuth token loading
├── providers/          # Document provider implementations
│   ├── IDocumentProvider.ts  # Provider interface
│   ├── GoogleDocsProvider.ts # Google Docs implementation
│   └── DocxProvider.ts       # DOCX stub (future)
├── converters/         # Format conversion (CONSOLIDATED)
│   ├── IFormatConverter.ts   # Converter interface + types + registry
│   ├── GoogleDocsConverter.ts # Google Docs implementation
│   ├── DocxConverter.ts      # DOCX stub (future)
│   ├── md-to-ir.ts           # Markdown → IR
│   ├── ir-to-md.ts           # IR → Markdown
│   ├── docs-to-ir.ts         # Google Docs → IR
│   ├── ir-to-docs.ts         # IR → Docs API requests
│   ├── image-extractor.ts    # Image placeholder handling
│   ├── config.ts             # Converter configuration
│   ├── debug.ts              # Debug utilities
│   ├── types.ts              # Internal type definitions
│   └── index.ts              # Main exports
├── imageHandler.ts     # GCS image upload/cleanup
├── mapping.ts          # Local binding storage
├── poller.ts           # Drive Changes polling
├── structure.ts        # Document structure analysis
└── noteListRenderer.ts # Sync status indicators
```

## Architecture Diagram

```mermaid
flowchart TB
    subgraph Runtime["runtime/index.js (thin wrapper)"]
        Entry["Entry point + command registration"]
    end
    
    subgraph Commands["Commands (thin orchestration)"]
        Push["pushNote"]
        Pull["pullNote"]
        Export["exportNotebook"]
        Bind["bindNote"]
        Other["...other commands"]
    end
    
    subgraph Services["Shared Services"]
        Context["SyncContext"]
        Batch["batchOperations"]
        BGPoll["backgroundPoller"]
        NoteOps["NoteOperations"]
        SyncFolder["SyncFolderManager"]
    end
    
    subgraph Providers["Document Providers"]
        IProvider["IDocumentProvider"]
        GoogleProvider["GoogleDocsProvider"]
        DocxProvider["DocxProvider (stub)"]
    end
    
    subgraph Converters["Format Converters"]
        IConverter["IFormatConverter"]
        GoogleConverter["GoogleDocsConverter"]
        DocxConverter["DocxConverter (stub)"]
        Core["Core: md-to-ir, ir-to-md, docs-to-ir, ir-to-docs"]
    end
    
    Entry --> Commands
    Entry --> Batch
    Entry --> BGPoll
    Commands --> Services
    Commands --> IProvider
    Batch --> Push
    Batch --> Pull
    IProvider -.-> GoogleProvider
    IProvider -.-> DocxProvider
    GoogleProvider --> Converters
    IConverter -.-> GoogleConverter
    IConverter -.-> DocxConverter
    GoogleConverter --> Core
```

## Key Abstractions

### IDocumentProvider

Provider-agnostic interface for document operations:

```typescript
interface IDocumentProvider {
  providerName: string;
  
  // Document operations
  createDocument(title: string, parentFolderId?: string): Promise<CreateDocumentResult>;
  getDocument(docId: string): Promise<DocumentWithContent>;
  updateDocument(docId: string, content: any, revisionId?: string): Promise<UpdateDocumentResult>;
  deleteDocument(docId: string): Promise<void>;
  
  // Folder operations
  ensureSyncFolder(): Promise<string>;
  createFolder(name: string, parentId?: string): Promise<FolderMetadata>;
  
  // Binding operations
  setDocumentBinding(docId: string, binding: DocumentBinding): Promise<void>;
  getDocumentBinding(docId: string): Promise<DocumentBinding | null>;
  
  // Change detection
  getRevisionId(docId: string): Promise<string | undefined>;
  hasDocumentChanged(docId: string, knownRevisionId: string): Promise<boolean>;
}
```

### IFormatConverter

Provider-agnostic interface for format conversion:

```typescript
interface IFormatConverter {
  formatName: string;
  
  fromMarkdown(markdown: string, config?: ConversionConfig): MarkdownToFormatResult;
  toMarkdown(content: any, config?: ConversionConfig): FormatToMarkdownResult;
  buildFormattingRequests(result: MarkdownToFormatResult, config?: ConversionConfig): any[];
}
```

### GoogleDocsConverter

Full implementation of IFormatConverter for Google Docs:

```typescript
class GoogleDocsConverter implements IFormatConverter {
  readonly formatName = 'google-docs';
  
  // Wraps: convertMarkdownToPlainAndStyles()
  fromMarkdown(markdown: string, config?: ConversionConfig): MarkdownToFormatResult;
  
  // Wraps: convertDocumentToMarkdown()
  toMarkdown(content: any, config?: ConversionConfig): FormatToMarkdownResult;
  
  // Wraps: buildDocsStyleUpdateRequests()
  buildFormattingRequests(result: MarkdownToFormatResult, config?: ConversionConfig): any[];
}
```

### SyncContext

Consolidates authentication and API client creation:

```typescript
interface SyncContext {
  google: any;      // googleapis module
  auth: any;        // OAuth2 client
  drive: any;       // Pre-created Drive client (v3)
  docs: any;        // Pre-created Docs client (v1)
  provider: GoogleDocsProvider;  // Document provider
  installDir: string;
  dataDir: string;
}

// Usage in commands:
const ctx = await createSyncContext(installDir, dataDir);
const files = await ctx.drive.files.list({ ... });
```

### batchOperations

Handles multi-note operations with proper dialogs:

```typescript
// Push/pull/unbind multiple notes at once
await batchPush({ j, installDir, dataDir, noteIds, debugEnabled });
await batchPull({ j, installDir, dataDir, noteIds, debugEnabled });
await batchUnbind({ j, dataDir, noteIds });
```

### NoteOperations

Common Joplin note helpers:

```typescript
// Get selected note(s)
const noteId = await getSelectedNoteId(j);
const noteIds = await getEffectiveNoteIds(j, noteIdsFromContextMenu);

// Get note data
const note = await getNoteById(j, noteId, ['id', 'title', 'body']);

// Get notes in folder
const notes = await getNotesInFolder(j, folderId, { orderBy: 'user_created_time' });

// Determine target folder for new notes
const targetFolderId = await determineTargetFolder(j);
```

## Implementation Status

| Component | Status | Notes |
|-----------|--------|-------|
| SyncContext | ✅ Done | Consolidates auth + API clients + provider |
| SyncFolderManager | ✅ Done | Centralized folder operations |
| NoteOperations | ✅ Done | Common Joplin helpers including multi-select |
| batchOperations | ✅ Done | Multi-note push/pull/unbind |
| backgroundPoller | ✅ Done | Interval-based auto-sync |
| styledDialogs | ✅ Done | Theme-aware dialogs |
| IDocumentProvider | ✅ Done | Interface defined |
| GoogleDocsProvider | ✅ Done | Full implementation |
| IFormatConverter | ✅ Done | Interface defined |
| GoogleDocsConverter | ✅ Done | Full implementation wrapping core converters |
| DocxProvider | 🔲 Stub | Ready for implementation |
| DocxConverter | 🔲 Stub | Ready for implementation |
| Command refactoring | ✅ Done | Using new services |
| runtime/index.js | ✅ Done | Thin wrapper (254 lines) |

## Future: Adding DOCX Support

When DOCX export is prioritized:

### 1. Implement DocxProvider

Location: `src/providers/DocxProvider.ts`

- Use `docx` npm package for file generation
- Store bindings in document custom properties or sidecar files
- Output to configurable directory

### 2. Implement DocxConverter

Location: `src/converters/DocxConverter.ts`

- Map Markdown headings to DOCX heading styles
- Map inline formatting to text runs
- Handle images and links

### 3. Add Provider Selection

- User setting for default provider
- Per-command provider override
- UI for choosing export format

## Preserved Components

These remain unchanged to maintain stability:

| Component | Reason |
|-----------|--------|
| `runtime/index.js` | Plugin entry point (thin wrapper, dynamic requires) |
| `google-api-tests/` | API exploration sandbox (test before implementing) |
| `mapping.ts` | Local binding storage format |

## Related Pages

- [[Architecture Overview]] - Joplin's architecture and plugin integration
- [[GDocs Sync Design]] - Core sync architecture and flows
- [[Notebook Export Design]] - Multi-tab document sync plans
