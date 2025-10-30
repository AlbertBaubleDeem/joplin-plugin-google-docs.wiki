# Notebook Export to Multi-tab Google Docs

This page documents the design and implementation plan for exporting Joplin notebooks as multi-tabbed Google Docs.

## Overview

This feature enables users to:
- Export entire Joplin notebooks as single Google Docs with multiple tabs
- Maintain existing single-note export capability
- Track sync relationships at both note and notebook levels
- Convert between single-note and notebook sync modes

## Key Design Decisions

### 1. Sync Granularity Tracking

Track whether notes are synced as:
- **Single note** → Single Google Doc (existing behavior)
- **Part of notebook** → Tab within a multi-tab Google Doc

**Data Model Extensions**:
```typescript
// Extended NoteBinding
type NoteBinding = {
  fileId: string;
  tabId?: string;
  syncMode?: 'single' | 'notebook';  // NEW
  parentNotebookId?: string;          // NEW
  lastKnownRevisionId?: string;
  lastSyncTs?: number;
};

// New notebook tracking
type Mapping = {
  notes: Record<string, NoteBinding>;
  notebooks: Record<string, {        // NEW
    fileId: string;                  // Google Doc ID
    noteIds: string[];               // Notes synced as tabs
    lastSyncTs?: number;
  }>;
  syncFolderId?: string;
};
```

### 2. User Interface

**Commands**:
1. Export Note as Single Doc (existing)
2. **Export Notebook as Multi-tab Doc** (new)
3. Convert Single → Notebook sync (new)
4. Convert Notebook → Single sync (new)

**Visual Indicators**:
- 📄 = Single note sync
- 📚 = Part of notebook sync
- ❌ = Not synced

**UI Integration**: ✓ Right-click on notebook/folder in Joplin

### 3. Google Docs Structure

**Multi-tab Document Format**:
```
Google Doc: "My Notebook Name"
├── Tab 1: "Note 1 Title"
├── Tab 2: "Note 2 Title"
└── Tab 3: "Note 3 Title"
```

**AppProperties Schema**:
```json
{
  "joplinNotebookId": "notebook-id",
  "pluginId": "io.radvana.joplin.google-docs",
  "syncMode": "notebook",
  "noteTabMapping": {
    "note-id-1": "tab-id-1",
    "note-id-2": "tab-id-2"
  }
}
```

### 4. User Decisions

Based on user feedback, the following decisions were made:

1. **Tab Ordering**: By note creation time (`user_created_time`)
2. **Size Limits**: 
   - Warn if > 50 notes
   - Error if > 100 notes (Google Docs hard limit)
   - Check total character count (max 1.02M)
3. **Sync Behavior**: Sync only the changed tab, not entire document
4. **Mixed Modes**: Force consistency - migrate individual notes to notebook sync
5. **UI Integration**: Right-click on notebook adds "Export as Multi-tab Google Doc"

## Implementation Plan

### Phase 1: Infrastructure
- [ ] Extend mapping types to support notebook tracking
- [ ] Add Tabs API support for creating multi-tab docs
- [ ] Helper to get all notes in folder: `j.data.get(['folders', folderId, 'notes'])`

### Phase 2: Export Notebook Command
- [ ] Create `exportNotebook.ts`
- [ ] Get selected folder/notebook
- [ ] Fetch all notes in folder
- [ ] Create multi-tab Google Doc
- [ ] Export each note as a tab
- [ ] Update mapping with notebook relationship

### Phase 3: Sync Logic Updates
- [ ] Update poller for notebook-aware sync
- [ ] Implement per-tab change detection
- [ ] Handle note additions/removals from notebook
- [ ] Tab-aware push/pull operations

### Phase 4: UI Integration
- [ ] Add notebook context menu item
- [ ] Add status indicators to note list
- [ ] Show sync mode in note properties

### Phase 5: Conversion Commands
- [ ] Single → Notebook migration
- [ ] Notebook → Single extraction
- [ ] Handle legacy document cleanup

## Edge Cases

### Mixed Sync Modes
When exporting a notebook containing individually synced notes:
1. Create new multi-tab doc with all notes
2. Rename original docs to "(Legacy)"
3. Remove bindings from legacy docs
4. Update all mappings to notebook mode

### Performance Optimization
```javascript
// Track individual tab revisions
type NotebookBinding = {
  fileId: string;                    
  tabRevisions: {                    
    [noteId: string]: {
      tabId: string;
      lastRevisionId: string;
      lastSyncTs: number;
    }
  };
};
```

### Right-Click Menu Implementation
```javascript
// Register command
await j.commands.register({
  name: 'gdocsExportNotebook',
  label: 'Google Docs Sync: Export Notebook',
  execute: async () => {
    const folder = await j.workspace.selectedFolder();
    if (!folder) {
      await j.views.dialogs.showMessageBox('Please select a notebook first');
      return;
    }
    
    const mod = require(path.join(installDir, 'dist/commands/exportNotebook.js'));
    await mod.exportNotebook({ j, installDir, dataDir, folderId: folder.id });
  },
});

// Add to folder context menu
await j.views.menuItems.create('notebookExportMenu', 'exportNotebook', {
  label: 'Export as Multi-tab Google Doc',
  commandName: 'gdocsExportNotebook',
}, MenuItemLocation.FolderContextMenu);
```

## Technical Challenges

1. **Tab Ordering**: Maintain consistent order by `user_created_time`
2. **Performance**: Incremental sync only changed tabs
3. **Permissions**: Ensure app can create/modify multi-tab docs
4. **Conflict Resolution**: Smart merge at tab level

## Benefits

- **Organization**: Related notes stay together
- **Sharing**: Share entire notebooks as single documents
- **Navigation**: Use Google Docs tab UI
- **Efficiency**: Fewer Google Docs to manage

## Future Enhancements

1. Nested notebooks as tab groups
2. Templates with predefined tabs
3. Bulk notebook export
4. Tab reordering support

## Next Steps

1. ✅ Design decisions made
2. Implement Phase 1 (extend mapping types)
3. Create `exportNotebook.ts` with legacy migration
4. Add tab ordering by creation time
5. Implement single-tab sync
6. Add right-click menu integration
7. Test with various notebook sizes

## References

- Google Docs tab limits: 100 tabs max, 1.02M total characters
- Tabs API: Available via `documents.get({ includeTabsContent: true })`
- Note ordering: Use `user_created_time` field from Joplin data API
