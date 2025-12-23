# Provider-Agnostic Architecture (December 2025)

This document describes the refactored plugin architecture that enables support for multiple document providers (Google Docs, DOCX export, and future backends).

## Goals

1. **Code deduplication** – Consolidate repeated patterns across commands
2. **Provider-agnostic design** – Abstract cloud operations so DOCX (and others) can be added later
3. **Preserve stability** – Keep `runtime/index.js` and `google-api-tests/` as-is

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
│   └── ...
├── services/           # Shared utilities
│   ├── SyncContext.ts      # Auth + API client consolidation
│   ├── SyncFolderManager.ts # Sync folder resolution/creation
│   ├── NoteOperations.ts    # Common Joplin note helpers
│   └── auth.ts              # OAuth token loading
├── providers/          # Document provider implementations
│   ├── IDocumentProvider.ts  # Provider interface
│   ├── GoogleDocsProvider.ts # Google Docs implementation
│   └── DocxProvider.ts       # DOCX stub (future)
├── converters/         # Format conversion
│   ├── IFormatConverter.ts   # Converter interface
│   ├── DocxConverter.ts      # DOCX stub (future)
│   └── index.ts
├── converter.ts        # Current Markdown ↔ Google Docs converter
├── mapping.ts          # Local binding storage
├── poller.ts           # Drive Changes polling
└── structure.ts        # Document structure analysis
```

## Architecture Diagram

```mermaid
flowchart TB
    subgraph Runtime["runtime/index.js (unchanged)"]
        Entry["Entry point"]
    end
    
    subgraph Commands["Commands (thin orchestration)"]
        Push["pushNote"]
        Pull["pullNote"]
        Export["exportNotebook"]
        Other["...other commands"]
    end
    
    subgraph Services["Shared Services"]
        Context["SyncContext"]
        SyncFolder["SyncFolderManager"]
        NoteOps["NoteOperations"]
    end
    
    subgraph Providers["Document Providers"]
        IProvider["IDocumentProvider"]
        GoogleProvider["GoogleDocsProvider"]
        DocxProvider["DocxProvider (stub)"]
    end
    
    subgraph Converters["Format Converters"]
        IConverter["IFormatConverter"]
        DocxConverter["DocxConverter (stub)"]
    end
    
    Entry --> Commands
    Commands --> Services
    Commands --> IProvider
    IProvider -.-> GoogleProvider
    IProvider -.-> DocxProvider
    GoogleProvider --> Converters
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

### SyncContext

Consolidates authentication and API client creation:

```typescript
interface SyncContext {
  google: any;      // googleapis module
  auth: any;        // OAuth2 client
  drive: any;       // Pre-created Drive client (v3)
  docs: any;        // Pre-created Docs client (v1)
  installDir: string;
  dataDir: string;
}

// Usage in commands:
const ctx = await createSyncContext(installDir, dataDir);
const files = await ctx.drive.files.list({ ... });
```

### SyncFolderManager

Centralized sync folder operations:

```typescript
// Ensures sync folder exists, creating if necessary
const syncFolderId = await ensureSyncFolder(ctx.drive, dataDir);

// Create subfolders for notebook export
const notebookFolderId = await createSubfolder(ctx.drive, syncFolderId, 'My Notebook');
```

### NoteOperations

Common Joplin note helpers:

```typescript
// Get selected note
const noteId = await getSelectedNoteId(j);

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
| SyncContext | ✅ Done | Consolidates auth + API clients |
| SyncFolderManager | ✅ Done | Centralized folder operations |
| NoteOperations | ✅ Done | Common Joplin helpers |
| IDocumentProvider | ✅ Done | Interface defined |
| GoogleDocsProvider | ✅ Done | Full implementation |
| IFormatConverter | ✅ Done | Interface defined |
| DocxProvider | 🔲 Stub | Ready for implementation |
| DocxConverter | 🔲 Stub | Ready for implementation |
| Command refactoring | ✅ Done | Using new services |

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
| `runtime/index.js` | Plugin entry point (dynamic requires work in Joplin) |
| `google-api-tests/` | API exploration sandbox (test before implementing) |
| `mapping.ts` | Local binding storage format |
| `converter.ts` | Current MD ↔ Docs converter (will implement IFormatConverter later) |

## Related Pages

- [[Architecture Overview]] - Joplin's architecture and plugin integration
- [[GDocs Sync Design]] - Core sync architecture and flows
- [[Notebook Export Design]] - Multi-tab document sync plans

