# Plugin Settings Persistence

This document explains where Joplin stores plugin settings and how to properly reset them during development/testing.

## Storage Locations

Joplin stores plugin settings in **two different locations**, depending on the `storage` property in the setting definition:

| Storage Type | Location | Default |
|-------------|----------|---------|
| `SettingStorage.Database` | `database.sqlite` | **Yes** |
| `SettingStorage.File` | `settings.json` | No |

### Default Behavior (Database Storage)

By default, all plugin settings are stored in **Joplin's SQLite database**, NOT in `settings.json`.

```
JoplinProfile/
├── database.sqlite      ← Plugin settings stored here (default)
├── settings.json        ← Core Joplin settings only
├── plugin-data/         ← Plugin runtime data (mappings, etc.)
├── plugins/             ← Installed plugins (.jpl files)
└── cache/               ← Extracted plugin code
```

### Database Schema

Plugin settings are stored in the `settings` table with keys formatted as:

```
plugin-{PLUGIN_ID}.{SETTING_NAME}
```

For example:
```
plugin-io.github.albertbaubledeem.joplin.google-docs.gcsBucketName
plugin-io.github.albertbaubledeem.joplin.google-docs.enableSyncIcons
plugin-io.github.albertbaubledeem.joplin.google-docs.wizardCompleted
```

## Implications

### Settings Persist After "Uninstall"

When you delete these items:
- `plugins/` directory
- `plugin-data/` directory  
- `cache/` directory
- `tmp/` directory
- Plugin entries in `settings.json`

**The settings in `database.sqlite` remain intact!**

This is why settings appear "prefilled" after reinstalling a plugin.

### Why This Matters for Development

During development and testing, you may want to simulate a fresh install. Deleting the plugin files is NOT enough - the database retains all settings.

## How to Reset Plugin Settings

### Option 1: SQLite Command (Recommended for Development)

```bash
sqlite3 /path/to/JoplinProfile/database.sqlite \
  "DELETE FROM settings WHERE key LIKE 'plugin-io.github.albertbaubledeem.joplin.google-docs%';"
```

### Option 2: Use a Fresh Profile

Create a new Joplin profile for testing - this ensures a completely clean slate.

### Option 3: Use SettingStorage.File (Not Recommended)

Plugin developers can specify `storage: SettingStorage.File` in their setting definitions to store settings in `settings.json` instead. However, this is:
- Less common
- May have different behavior across Joplin versions
- Not recommended for most use cases

## Code Example

When registering settings, the storage is implicitly `SettingStorage.Database`:

```typescript
await joplin.settings.registerSettings({
  mySettingKey: {
    value: 'default',
    type: SettingItemType.String,
    section: 'mySection',
    public: true,
    label: 'My Setting',
    // storage: SettingStorage.Database  ← implicit default
  },
});
```

To use file storage (not recommended):

```typescript
import { SettingStorage } from 'api/types';

await joplin.settings.registerSettings({
  mySettingKey: {
    value: 'default',
    type: SettingItemType.String,
    section: 'mySection',
    public: true,
    label: 'My Setting',
    storage: SettingStorage.File,  // Store in settings.json
  },
});
```

## References

- [Joplin Forum: Location of Plugin Settings](https://discourse.joplinapp.org/t/location-of-plugin-settings/20172)
- [Joplin User Profile Specification](https://joplinapp.org/help/dev/spec/user_profile/)
- [Joplin Plugin API: SettingItem Interface](https://joplin-utils.rxliuli.com/en-US/api/joplin-plugin-api/interfaces/SettingItem.html)

## Summary

| What you delete | Settings reset? |
|----------------|-----------------|
| `plugins/` folder | ❌ No |
| `plugin-data/` folder | ❌ No |
| `cache/` folder | ❌ No |
| `settings.json` entries | ❌ No |
| `database.sqlite` entries | ✅ Yes |
| Entire JoplinProfile | ✅ Yes |

