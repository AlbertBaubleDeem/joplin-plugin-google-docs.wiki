# Notebook Export Design

This page documents the design and implementation of exporting Joplin notebooks to Google Docs.

> **Note**: The original plan to create multi-tab Google Docs was not possible due to Google Docs API limitations. The API does not support programmatic tab creation. See the [feature request on Google Issue Tracker](https://issuetracker.google.com/issues/375867285).

## Implemented Solution: Folder-based Export

Due to the API limitations, we implemented an alternative approach:

### What was implemented:
1. **Google Drive Folder Creation**: Each notebook is exported as a Google Drive folder
2. **Individual Documents**: Each note becomes a separate Google Doc within the folder
3. **Selective Export**: Only exports notes that aren't already synced
4. **Maintains Flexibility**: Notes can be individually moved/organized while maintaining sync

### How it works:
- Right-click on a notebook → "Export Notebook"
- Creates a Google Drive folder with the notebook name
- Exports each unsynced note as a Google Doc in that folder
- Already synced notes are skipped (respects existing bindings)
- Each note maintains its individual sync relationship

## Original Multi-tab Design (Future TODO)

Once Google provides the tab creation API, we plan to implement:
- Export entire Joplin notebooks as single Google Docs with multiple tabs
- Track sync relationships at both note and notebook levels
- Convert between folder-based and tab-based organization

## Current Implementation Details

### 1. Simplified Sync Model

All notes are synced individually, regardless of how they were exported:
- Each note has a 1:1 relationship with a Google Doc
- No distinction between "single" vs "notebook" sync modes
- Notes can be freely organized in both Joplin and Google Drive

**Current Data Model**:
```typescript
type NoteBinding = {
  fileId: string;               // Google Doc ID
  tabId?: string;               // For future tab support
  lastKnownRevisionId?: string;
  lastSyncTs?: number;
};

type NotebookBinding = {
  fileId: string;               // Google Drive folder ID
  noteIds: string[];            // Notes exported in this batch
  lastSyncTs?: number;
};
```

### 2. User Interface

**Implemented Commands**:
1. Export Note as Single Doc (existing)
2. **Export Notebook** - Creates folder with individual docs
3. Visual sync indicators in note list

**Visual Indicators**:
- 📄 (Google Docs icon) = Synced with Google Docs
- No icon = Not synced

**UI Integration**: 
- ✓ Right-click on notebook → "Export Notebook"
- ✓ Sync status icons in note list (requires Joplin 3.3.13+)

### 3. Google Drive Structure

**Current Implementation**:
```
Google Drive Folder: "My Notebook Name"
├── Note 1 Title.gdoc
├── Note 2 Title.gdoc
└── Note 3 Title.gdoc
```

**AppProperties Schema** (per document):
```json
{
  "joplinNoteId": "note-id",
  "pluginId": "io.radvana.joplin.google-docs",
  "joplinNotebookId": "notebook-id"  // Optional, for tracking batch exports
}
```

### 4. Implementation Behavior

The current folder-based export:

1. **Note Selection**: Only exports unsynced notes
2. **Size Limits**: No practical limits (each doc has its own 1.02M limit)
3. **Sync Behavior**: Each note syncs independently
4. **Mixed Notebooks**: Already synced notes are skipped, preserving existing relationships
5. **Flexibility**: Notes can be moved/reorganized without breaking sync

## Implementation Status

### ✅ Completed Features

1. **Infrastructure**:
   - ✓ Extended mapping types with `NotebookBinding`
   - ✓ Helper to get all notes in folder
   - ✓ Visual sync indicators in note list

2. **Export Notebook Command**:
   - ✓ Created `exportNotebook.ts`
   - ✓ Get selected folder/notebook
   - ✓ Fetch all notes in folder
   - ✓ Create Google Drive folder
   - ✓ Export each unsynced note as individual doc
   - ✓ Update mapping with batch export info

3. **UI Integration**:
   - ✓ Added notebook context menu item
   - ✓ Added sync status indicators (Google Docs icon)
   - ✓ Proper handling of already synced notes

### ❌ Not Implemented (Due to API Limitations)

1. **Multi-tab Document Creation**:
   - Cannot create tabs programmatically
   - Waiting for Google to add this API capability
   - Feature request: [Issue #375867285](https://issuetracker.google.com/issues/375867285)

2. **Tab-based Features**:
   - Per-tab change detection
   - Tab-aware push/pull operations
   - Single ↔ Notebook conversion commands

## Current Edge Cases Handled

### Mixed Notebooks
When exporting a notebook containing already synced notes:
1. Already synced notes are skipped
2. Only unsynced notes are exported to the new folder
3. User is notified how many notes were skipped
4. Existing sync relationships are preserved

## Benefits of Current Implementation

- **Flexibility**: Notes can be individually moved/organized
- **No Size Limits**: Each note has its own document
- **Selective Export**: Respects existing sync relationships
- **Simple Mental Model**: 1 note = 1 Google Doc always

## Future: Multi-tab Implementation

When Google adds tab creation to their API:

1. **Migration Path**: Convert folder exports to multi-tab docs
2. **Tab Benefits**: 
   - Single document to share
   - Better for related content
   - Google Docs native tab navigation
3. **Challenges to Solve**:
   - Tab ordering and management
   - Incremental sync per tab
   - Size limits (100 tabs, 1.02M chars total)

## References

- **API Limitation**: [Google Issue Tracker #375867285](https://issuetracker.google.com/issues/375867285)
- **Current Implementation**: See `plugin/src/commands/exportNotebook.ts`
- **Note List Renderer**: Requires Joplin 3.3.13+
