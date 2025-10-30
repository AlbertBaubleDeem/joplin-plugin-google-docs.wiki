# Google Docs Import/Picker Implementation

This page documents the implementation of the Google Docs import functionality, which allows users to browse and import existing Google Docs into Joplin.

## Implementation Decision

We implemented **Variant B - In-App Drive Browser (Dialog)** due to Joplin webview CSP restrictions that blocked the Google Picker API.

## Current Implementation

### Architecture

The picker is implemented as a native Joplin dialog that:
- Uses the Google Drive API to list documents
- Provides search functionality
- Allows multi-selection via checkboxes
- Always creates new Joplin notes (never updates existing ones)
- Skips already-bound documents with informative messages

### Key Features

1. **Search**: Enter key triggers search (using 'ok' button ID for submit behavior)
2. **Multi-select**: Checkboxes persist selection across searches
3. **Progress reporting**: Shows import progress and summary
4. **Theme support**: Uses Joplin CSS variables for consistent theming

### Technical Details

```javascript
// Command registration in runtime/index.js
await j.commands.register({
  name: 'gdocsOpenDrivePickerDialog',
  label: 'Google Docs Sync: Import/Bind (Dialog)',
  execute: async () => {
    const mod = require(path.join(installDir, 'dist/commands/drivePickerDialog.js'));
    const res = await mod.openDrivePickerDialog({ j, installDir, dataDir });
    await j.views.dialogs.showMessageBox(`Import complete: ${res.created} notes created`);
  },
});
```

### Dialog Layout

- **Width**: Uses full dialog width with `setFitToContent(false)`
- **Content area**: Max-width 900px, centered
- **Table height**: 50vh for optimal document visibility
- **No double scrolling**: Only the document table scrolls

### Import Behavior

1. **Always creates new notes**: Each selected document becomes a new Joplin note
2. **Duplicate prevention**: Skips documents already bound to notes
3. **Content import**: Fetches document content during import
4. **Revision tracking**: Sets `lastKnownRevisionId` and `lastSyncTs` to prevent overwrites

## Original Design Options

### Variant A — Google Picker (Not Implemented)

**Summary**: Use Google's official Picker UI widget inside a Joplin webview.

**Why not implemented**:
- Joplin's webview CSP blocks loading `https://apis.google.com/js/api.js`
- Would require API key in addition to OAuth
- Extra setup burden for users

**Original pros**:
- Familiar Google UX
- Native multi-select and filtering

### Variant B — In-App Drive Browser (Implemented)

**Summary**: Custom dialog using Drive API directly.

**Advantages**:
- No external scripts or API keys needed
- Full control over UX
- Works reliably within Joplin's security model
- Reuses existing OAuth authentication

## Future Enhancements

1. **Folder filtering**: Option to browse specific Drive folders
2. **Sync folder preference**: Default to showing docs from sync folder
3. **Notebook import**: Support for importing multi-tab docs as notebooks
4. **Pagination**: Handle large document collections
5. **Sort options**: Sort by name, date modified, etc.

## Known Limitations

1. **No dynamic search**: Joplin dialogs don't support real-time search updates
2. **Static buttons**: Can't dynamically show/hide buttons based on selection
3. **Enter key behavior**: Always triggers the first button in the dialog
4. **No folder navigation**: Currently shows flat list of all documents

## Usage

1. **Tools → Google Docs Sync: Import/Bind (Dialog)**
2. Search for documents (press Enter to search)
3. Select documents via checkboxes
4. Click "Import Selected" to create new Joplin notes
5. Review import summary

## Code Location

- Main implementation: `plugin/src/commands/drivePickerDialog.ts`
- Command registration: `plugin/runtime/index.js`
- Uses shared auth: `plugin/src/services/auth.ts`
