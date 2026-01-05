# Webpack Migration Guide: Joplin Plugin

This document details the complete migration of the Google Docs Sync plugin from a custom build system to the official Joplin plugin template using Yeoman and Webpack.

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Initial State Analysis](#initial-state-analysis)
3. [Migration Strategy](#migration-strategy)
4. [Phase 1: Template Generation](#phase-1-template-generation)
5. [Phase 2: Build System Integration](#phase-2-build-system-integration)
6. [Phase 3: Resolving Incompatibilities](#phase-3-resolving-incompatibilities)
7. [Phase 4: Runtime Dependencies](#phase-4-runtime-dependencies)
8. [Phase 5: Feature Restoration](#phase-5-feature-restoration)
9. [Phase 6: Final Working Solution](#phase-6-final-working-solution-static-bundling) ⭐
10. [Lessons Learned](#lessons-learned)
11. [Final Architecture](#final-architecture)

---

## Executive Summary

### Goal
Convert the plugin from a custom TypeScript build to the official Joplin plugin format (`.jpl`) using the Yeoman generator and Webpack bundler.

### Why Migrate?
- **Distribution**: Standard `.jpl` format for easy installation
- **Compatibility**: Ensures compatibility with Joplin's plugin loader
- **Maintainability**: Uses official tooling that stays current with Joplin updates

### Key Challenges Encountered
1. Dynamic `require()` calls incompatible with Joplin's plugin sandbox
2. `__dirname` pointing to Joplin internals instead of plugin directory
3. Joplin not extracting `node_modules` from jpl archives
4. Custom note list renderer requiring manual activation
5. OAuth token persistence across deployments

### Final Solution (TL;DR)
**Use static imports for everything** - let webpack bundle googleapis and google-auth-library directly into the plugin. This produces a compact 639KB jpl file that works reliably.

---

## Initial State Analysis

### Original Project Structure

```
plugin/
├── runtime/
│   └── index.js          # Main entry point (CommonJS)
├── src/
│   ├── commands/         # Command implementations
│   ├── services/         # Business logic services
│   ├── converters/       # Format conversion (MD ↔ IR ↔ Docs)
│   └── providers/        # Document provider abstraction
├── manifest.json         # Plugin metadata (root level)
├── package.json
└── tsconfig.json
```

### Original Build Process

```mermaid
flowchart LR
    subgraph Build["Custom Build"]
        TS[TypeScript Files] --> TSC[tsc compiler]
        TSC --> JS[JavaScript Files]
        JS --> Deploy[Direct Copy to Joplin]
    end
    
    subgraph Runtime["Runtime Loading"]
        Deploy --> Joplin[Joplin Plugin Loader]
        Joplin --> Dynamic["Dynamic require()"]
        Dynamic --> Modules[Load Modules at Runtime]
    end
```

### Key Characteristics of Original System

| Aspect | Original Implementation |
|--------|------------------------|
| Entry Point | `runtime/index.js` (CommonJS) |
| Module Loading | Dynamic `require()` with path resolution |
| External Deps | Loaded from `node_modules` at runtime |
| Build Output | Individual `.js` files |
| Distribution | Manual folder copy |

---

## Migration Strategy

### High-Level Plan

```mermaid
flowchart TB
    subgraph Phase1["Phase 1: Template"]
        A1[Generate Yeoman Template] --> A2[Copy API Types]
        A2 --> A3[Copy Webpack Config]
    end
    
    subgraph Phase2["Phase 2: Integration"]
        B1[Move manifest.json to src/] --> B2[Convert Entry Point]
        B2 --> B3[Update Imports]
    end
    
    subgraph Phase3["Phase 3: Compatibility"]
        C1[Fix Dynamic Requires] --> C2[Handle External Deps]
        C2 --> C3[Fix Module Resolution]
    end
    
    subgraph Phase4["Phase 4: Runtime"]
        D1[Configure Externals] --> D2[Copy node_modules]
        D2 --> D3[Preserve Tokens]
    end
    
    subgraph Phase5["Phase 5: Features"]
        E1[Restore Renderer] --> E2[Add Settings]
        E2 --> E3[Test All Features]
    end
    
    Phase1 --> Phase2 --> Phase3 --> Phase4 --> Phase5
```

### Decision Points

| Decision | Options Considered | Chosen Approach | Rationale |
|----------|-------------------|-----------------|-----------|
| googleapis bundling | Bundle vs External | External + copy node_modules | Too large to bundle (hangs webpack) |
| Dynamic requires | Refactor vs __non_webpack_require__ | __non_webpack_require__ | Minimal code changes |
| Renderer activation | Auto-set vs User setting | User setting with guidance | API doesn't allow auto-set |

---

## Phase 1: Template Generation

### Step 1.1: Generate Official Template

```bash
# Install Yeoman and Joplin generator
npm install -g yo generator-joplin

# Generate template in temporary directory
cd /tmp
mkdir joplin-plugin-temp && cd joplin-plugin-temp
yo joplin
```

### Step 1.2: Template Structure Analysis

The generated template provides:

```
joplin-plugin-temp/
├── api/                    # Joplin API TypeScript definitions
│   ├── Joplin.d.ts
│   ├── JoplinData.d.ts
│   ├── JoplinSettings.d.ts
│   ├── JoplinViews.d.ts
│   └── types.ts
├── src/
│   ├── index.ts           # Entry point
│   └── manifest.json      # Plugin metadata
├── webpack.config.js      # Build configuration
├── plugin.config.json     # Extra scripts config
├── tsconfig.json          # TypeScript config
└── package.json           # Dependencies
```

### Step 1.3: Files Copied to Plugin

```mermaid
flowchart LR
    subgraph Template["/tmp/joplin-plugin-temp/"]
        T1[api/]
        T2[webpack.config.js]
        T3[plugin.config.json]
        T4[tsconfig.json]
    end
    
    subgraph Plugin["plugin/"]
        P1[api/]
        P2[webpack.config.js]
        P3[plugin.config.json]
        P4[tsconfig.json]
    end
    
    T1 -->|copy| P1
    T2 -->|copy| P2
    T3 -->|copy| P3
    T4 -->|merge| P4
```

---

## Phase 2: Build System Integration

### Step 2.1: Manifest Migration

**Before:** `plugin/manifest.json` (root level)
**After:** `plugin/src/manifest.json` (inside src/)

```json
{
  "manifest_version": 1,
  "id": "io.github.albertbaubledeem.joplin.google-docs",
  "app_min_version": "2.6",
  "version": "1.0.0",
  "name": "Google Docs Sync",
  "description": "Sync Joplin notes with Google Docs",
  "author": "Albert Baubledeem",
  "homepage_url": "https://github.com/user/joplin-plugin-google-docs"
}
```

**Key Changes:**
- Moved to `src/` directory (webpack copies it to dist/)
- Lowered `app_min_version` from 3.5 to 2.6 for compatibility
- Updated plugin ID to match Joplin conventions

### Step 2.2: Entry Point Conversion

**Before:** `runtime/index.js` (CommonJS with dynamic requires)

```javascript
// Old pattern - dynamic module loading
function resolveMod(name) {
  return require(path.resolve(__dirname, '..', 'dist', name));
}

const { pushNote } = resolveMod('commands/pushNote');
const { pullNote } = resolveMod('commands/pullNote');
const { createSyncContext } = resolveMod('services/SyncContext');

// Plugin registration
joplin.plugins.register({
  onStart: async function() {
    // Commands registered with dynamic module references
  }
});
```

**After:** `src/index.ts` (Static ES6 imports)

```typescript
import joplin from 'api';
import { MenuItemLocation } from 'api/types';

// Note list renderer
import { createSyncStatusRenderer } from './noteListRenderer';

// Static imports - replacing dynamic resolveMod() calls
import { createSyncContext } from './services/SyncContext';
import { MinimalPoller } from './poller';
import * as dialogs from './services/styledDialogs';
import { isAuthError, handleAuthError } from './services/authErrorHandler';
import { batchPush, batchPull, batchUnbind } from './services/batchOperations';
import { createFromNote } from './commands/createFromNote';
import { bindCurrentNote } from './commands/bindNote';
import { isDebugEnabled, toggleConverterDebug } from './commands/toggleDebug';
import { openDrivePickerDialog } from './commands/drivePickerDialog';
import { exportNotebook } from './commands/exportNotebook';
import { runSetupWizard, isSetupNeeded } from './commands/setupWizard';
import { authorize } from './commands/authorize';
import { registerSettings } from './services/settings';
import { startBackgroundPoller, registerPollerSettingsListener } from './services/backgroundPoller';

// Get plugin directories (cached)
let _installDir: string = '';
let _dataDir: string = '';

async function getDirs(): Promise<{ installDir: string; dataDir: string }> {
  if (!_installDir) _installDir = (await joplin.plugins.installationDir()) || '';
  if (!_dataDir) _dataDir = (await joplin.plugins.dataDir()) || '';
  return { installDir: _installDir, dataDir: _dataDir };
}

// Auth error handling helper
async function handleError(e: unknown, errorPrefix: string): Promise<void> {
  const { installDir, dataDir } = await getDirs();
  
  if (isAuthError(e)) {
    console.log('[gdocs] handleError - detected auth error');
    await handleAuthError(joplin, e, installDir, dataDir);
  } else {
    const err = e as { response?: { data?: unknown }; message?: string };
    const raw = err?.response?.data || err?.message || e;
    const msg = (typeof raw === 'string') ? raw : JSON.stringify(raw, null, 2);
    console.error('[gdocs]', errorPrefix + ':', msg);
    await dialogs.showErrorDialog(joplin, errorPrefix, msg);
  }
}

// Plugin registration
joplin.plugins.register({
  onStart: async function() {
    console.log('[gdocs] Plugin onStart called');
    const { installDir, dataDir } = await getDirs();
    
    // Register settings
    await registerSettings(joplin);
    
    // Register commands...
  }
});
```

#### Key Differences in Entry Point Rewrite

| Aspect | Before (runtime/index.js) | After (src/index.ts) |
|--------|---------------------------|----------------------|
| Module loading | Dynamic `resolveMod()` | Static `import` |
| Type safety | None (JavaScript) | Full TypeScript |
| API import | `const joplin = require('api')` | `import joplin from 'api'` |
| Path resolution | Runtime computed | Compile-time resolved |
| Error handling | Basic try/catch | Centralized `handleError()` |

### Step 2.3: TypeScript Configuration

Added to `tsconfig.json`:

```json
{
  "compilerOptions": {
    "esModuleInterop": true,  // Required for default imports
    "moduleResolution": "node",
    "target": "ES2020",
    "module": "commonjs",
    "strict": true,
    "outDir": "dist"
  }
}
```

---

## Phase 3: Resolving Incompatibilities

### Incompatibility 1: Dynamic require() Calls

**Problem:** Webpack bundles all code statically. Dynamic `require()` with runtime-computed paths fails.

```typescript
// This FAILS in webpack:
const modulePath = path.resolve(installDir, 'node_modules/googleapis');
const { google } = require(modulePath);
```

**Error:**
```
Cannot find module 'A:\JoplinProfile\plugins\...\node_modules\googleapis'
```

**Solution:** Use `__non_webpack_require__` directive

#### Complete Rewrite: `src/services/auth.ts`

```typescript
import * as fs from 'fs';
import * as path from 'path';

// Declare __non_webpack_require__ for TypeScript
declare const __non_webpack_require__: NodeRequire;

export async function getAuthFromInstallDir(installDir: string): Promise<{ google: any; auth: any }>{
  // Load env from installDir/.env if present
  const envPath = path.resolve(installDir, '.env');
  if (fs.existsSync(envPath)) {
    const env = fs.readFileSync(envPath, 'utf8');
    for (const line of env.split('\n')) {
      const m = line.match(/^([A-Z0-9_]+)=(.*)$/);
      if (m) (process as any).env[m[1]] = m[2];
    }
  }
  
  // OAuth tokens
  const tokenPath = path.resolve(installDir, '.token.json');
  const tokens = JSON.parse(fs.readFileSync(tokenPath, 'utf8'));
  
  // Use __non_webpack_require__ to bypass webpack bundling
  // This tells webpack to leave this require alone and let Node.js handle it at runtime
  const nodeModulesPath = path.resolve(installDir, 'node_modules');
  const googleapisPath = path.join(nodeModulesPath, 'googleapis');
  
  // eslint-disable-next-line @typescript-eslint/no-var-requires
  const { google } = __non_webpack_require__(googleapisPath);
  
  const auth = new google.auth.OAuth2(
    (process as any).env.GOOGLE_CLIENT_ID,
    (process as any).env.GOOGLE_CLIENT_SECRET,
    (process as any).env.GOOGLE_REDIRECT_URI,
  );
  auth.setCredentials(tokens);
  return { google, auth };
}
```

#### Why This Works

1. `__non_webpack_require__` is a webpack-specific directive
2. Webpack replaces it with regular `require()` in the output
3. The path is computed at runtime, not bundled
4. Node.js loads googleapis from the copied `node_modules/` at runtime

### Incompatibility 2: Large External Dependencies

**Problem:** googleapis has ~92 transitive dependencies. Bundling causes webpack to hang.

```mermaid
flowchart TB
    subgraph Problem["Bundling Problem"]
        G[googleapis] --> D1[google-auth-library]
        G --> D2[googleapis-common]
        D1 --> D3[gaxios]
        D1 --> D4[gtoken]
        D2 --> D5[qs]
        D2 --> D6[extend]
        D3 --> D7[node-fetch]
        D7 --> D8[...]
    end
    
    subgraph Impact["Impact"]
        Problem --> H[Webpack hangs]
        Problem --> S[Bundle too large]
    end
```

**Solution:** Mark as external + copy node_modules

In `webpack.config.js`:
```javascript
// Initially tried externals (caused other issues)
externals: {
  'googleapis': 'commonjs googleapis',
}
```

Final solution: Remove externals, use `__non_webpack_require__` and copy node_modules in deploy script.

### Incompatibility 3: exports is not defined

**Problem:** Webpack output format incompatible with Joplin's plugin loader.

**Error:**
```
Uncaught ReferenceError: exports is not defined at index.js:1:64572
```

**Investigation:** This error occurred when using webpack externals with CommonJS format. The generated code referenced `exports` without proper wrapping.

**Solution:** Removed `externals` configuration and used `__non_webpack_require__` for dynamic loading instead.

### Incompatibility 4: Note List Renderer Not Showing

**Problem:** Custom renderer registered but not visible in UI.

**Root Cause:** Joplin stored the old renderer ID in settings, but new plugin had different ID.

**Solution:**
1. Check `notes.listRendererId` in Joplin's `settings.json`
2. Either clear it or set to new renderer ID
3. Added setting toggle for user control

---

## Phase 4: Runtime Dependencies

### Deploy Script Evolution

**Original:** Simple copy

```bash
cp -r dist/* "$DEST/"
```

**Problem:** googleapis needs full node_modules tree at runtime

#### Complete Rewrite: `scripts/deploy-wsl.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

ROOT_DIR="$(cd "$(dirname "$0")"/.. && pwd)"
pushd "$ROOT_DIR" >/dev/null

# Load optional .env (export all vars while sourcing)
if [ -f .env ]; then
  set -a
  source ./.env
  set +a
fi

# Resolve destination: CLI arg > JOPLIN_PLUGIN_DEST (required)
if [ "${1-}" != "" ]; then
  DEST="$1"
elif [ -n "${JOPLIN_PLUGIN_DEST:-}" ]; then
  DEST="$JOPLIN_PLUGIN_DEST"
else
  echo "[deploy] ERROR: Destination not set. Pass it as an argument or set JOPLIN_PLUGIN_DEST in .env"
  exit 1
fi

echo "[deploy] Destination: $DEST"

echo "[deploy] Building..."
npm run dist

echo "[deploy] Deploying from dist/..."
rm -rf "$DEST"
mkdir -p "$DEST"
cp -r dist/* "$DEST/"

# Copy entire node_modules for runtime dependencies (googleapis has ~92 transitive deps)
if [ -d "$ROOT_DIR/node_modules" ]; then
  echo "[deploy] Copying node_modules for runtime dependencies..."
  cp -r "$ROOT_DIR/node_modules" "$DEST/"
fi

# Copy .env file for OAuth credentials and GCS settings
if [ -f "$ROOT_DIR/.env" ]; then
  cp "$ROOT_DIR/.env" "$DEST/.env"
  echo "[deploy] Copied .env to destination"
fi

# Optional: copy markdown mapping config
mkdir -p "$DEST/config"
if [ -f "$ROOT_DIR/config/md-mapping.json" ]; then
  cp "$ROOT_DIR/config/md-mapping.json" "$DEST/config/md-mapping.json"
fi

echo "[deploy] Done."
echo "[deploy] JPL file available at: $ROOT_DIR/publish/*.jpl"
```

#### Known Issue: Token Loss on Redeploy

The `rm -rf "$DEST"` deletes everything including `.token.json`, requiring re-authorization.

**Recommended Enhancement:**

```bash
# Backup token before delete
if [ -f "$DEST/.token.json" ]; then
  cp "$DEST/.token.json" /tmp/.token.json.backup
fi

rm -rf "$DEST"
mkdir -p "$DEST"
cp -r dist/* "$DEST/"

# Restore token file
if [ -f /tmp/.token.json.backup ]; then
  mv /tmp/.token.json.backup "$DEST/.token.json"
  echo "[deploy] Restored .token.json"
fi
```

### Runtime Module Loading Architecture

```mermaid
sequenceDiagram
    participant J as Joplin
    participant P as Plugin Bundle
    participant N as node_modules
    participant G as googleapis
    
    J->>P: Load plugin
    P->>P: Execute bundled code
    P->>N: __non_webpack_require__(googleapis)
    N->>G: Load googleapis + deps
    G-->>P: Return google API client
    P-->>J: Plugin ready
```

### Token Preservation Issue

**Problem:** Deploy script deletes entire destination, losing `.token.json`

**Current Behavior:**
```bash
rm -rf "$DEST"  # Deletes tokens!
```

**Recommended Fix:**
```bash
# Backup token before delete
if [ -f "$DEST/.token.json" ]; then
  cp "$DEST/.token.json" /tmp/.token.json.backup
fi

rm -rf "$DEST"
mkdir -p "$DEST"

# Restore after copy
if [ -f /tmp/.token.json.backup ]; then
  mv /tmp/.token.json.backup "$DEST/.token.json"
fi
```

---

## Phase 5: Feature Restoration

### OAuth Scope Configuration

**Problem:** Image uploads to GCS failing with 403 errors.

**Investigation:**
```
Response status: 200        # Upload OK
Setting public ACL...
ERROR: Provided scope(s) are not authorized
```

**Root Cause:** OAuth scopes didn't include GCS permissions.

#### Complete Rewrite: `src/services/oauthServer.ts` (Scope Section)

```typescript
/**
 * OAuth Authorization Server
 * 
 * Handles the OAuth 2.0 authorization flow by:
 * 1. Starting a local HTTP server to receive callbacks
 * 2. Generating the Google authorization URL
 * 3. Exchanging authorization codes for tokens
 * 4. Saving tokens to the plugin directory
 */

import * as http from 'http';
import * as fs from 'fs';
import * as path from 'path';
import * as url from 'url';

// OAuth scopes required by the plugin
// - drive.file: Only files created by this app or explicitly opened by user
// - documents: Read/write access to Google Docs
// - devstorage.full_control: Upload images to GCS and set public ACLs for embedding in docs
const OAUTH_SCOPES = [
  'https://www.googleapis.com/auth/drive.file',
  'https://www.googleapis.com/auth/documents',
  'https://www.googleapis.com/auth/devstorage.full_control',
];
```

#### Scope Evolution During Migration

| Stage | Scopes | Result |
|-------|--------|--------|
| Master branch | drive.file, documents | Images fail silently |
| Initial webpack | drive.file, documents | Images fail with 403 |
| Added read_write | + devstorage.read_write | Upload OK, ACL fails |
| Final fix | + devstorage.full_control | Full image sync works |

**Note:** After changing scopes, users must re-authorize to get a new token with the updated permissions.

### Settings Integration

Added new settings for webpack version:

| Setting | Type | Default | Purpose |
|---------|------|---------|---------|
| enableSyncIcons | Boolean | true | Register custom note list renderer |
| gcsBucketName | String | "" | GCS bucket for image sync |

#### Complete Rewrite: Settings Added to `src/services/settings.ts`

```typescript
// Setting keys (exported for use elsewhere)
export const SETTING_KEYS = {
  CLIENT_ID: 'clientId',
  CLIENT_SECRET: 'clientSecret',
  POLL_INTERVAL_MINUTES: 'pollIntervalMinutes',
  AUTO_SYNC_ENABLED: 'autoSyncEnabled',
  SYNC_FOLDER_ID: 'syncFolderId',
  DEBUG_MODE: 'debugMode',
  GCS_BUCKET_NAME: 'gcsBucketName',      // NEW
  ENABLE_SYNC_ICONS: 'enableSyncIcons',  // NEW
} as const;

// In registerSettings():

// Enable sync status icons in note list (positioned before Auto Sync)
[SETTING_KEYS.ENABLE_SYNC_ICONS]: {
  value: true,
  type: SettingItemType.Bool,
  section: SETTINGS_SECTION,
  public: true,
  label: 'Enable Sync Icons',
  description: 'Shows Google Docs sync icons in note list. Go to View → Note list style and select "Default with sync status".',
},

// GCS Bucket Name for image sync
[SETTING_KEYS.GCS_BUCKET_NAME]: {
  value: '',
  type: SettingItemType.String,
  section: SETTINGS_SECTION,
  public: true,
  label: 'GCS Bucket Name',
  description: 'Google Cloud Storage bucket for image sync. Leave empty to skip image syncing.',
},
```

#### Async GCS Bucket Getter

```typescript
/**
 * Get GCS bucket name from Joplin settings (async version)
 * Falls back to .env file if not set in settings
 */
export async function getGCSBucketNameAsync(joplin: any, installDir: string): Promise<string | undefined> {
  // First try Joplin settings
  try {
    const value = await joplin.settings.value(SETTING_KEYS.GCS_BUCKET_NAME);
    if (value && typeof value === 'string' && value.trim()) {
      return value.trim();
    }
  } catch {
    // Settings not available, fall through to .env
  }
  
  // Fallback to .env file
  const envSettings = loadSettingsFromEnv(installDir);
  return envSettings.gcsBucketName;
}
```

### Renderer Registration Flow

```mermaid
flowchart TB
    Start[Plugin Start] --> Check{enableSyncIcons?}
    Check -->|true| Register[Register Renderer]
    Check -->|false| Skip[Skip Registration]
    
    Register --> Selected{Renderer Selected?}
    Selected -->|no| Dialog[Show Guidance Dialog]
    Selected -->|yes| Ready[Ready to Display Icons]
    
    Dialog --> Manual[User: View → Note list style]
    Manual --> Ready
    
    Skip --> Default[Use Default Renderer]
```

#### Complete Rewrite: Renderer Registration in `src/index.ts`

```typescript
// Register note list renderer for sync status icons (only if enabled in settings)
const RENDERER_ID = 'io.github.albertbaubledeem.joplin.google-docs:gdocs-sync-renderer';
try {
  // Check if sync icons are enabled
  const enableSyncIcons = await joplin.settings.value('enableSyncIcons');
  
  if (enableSyncIcons) {
    const renderer = createSyncStatusRenderer(dataDir);
    await joplin.views.noteList.registerRenderer(renderer);
    console.log('[gdocs] Registered note list renderer:', RENDERER_ID);
    
    // Check if renderer is selected (inform user if not)
    try {
      const currentRenderer = await joplin.settings.globalValue('notes.listRendererId');
      if (!currentRenderer || !currentRenderer.includes('gdocs')) {
        // Show guidance dialog on how to select the renderer
        await dialogs.showInfoDialog(joplin, {
          title: 'Enable Sync Icons',
          message: 'Sync icons are enabled! One more step needed:',
          details: 'Go to View → Note list style and select "Default with sync status" to see Google Docs icons on synced notes.',
          icon: '📝',
        });
      }
    } catch {
      // Ignore - global value may not be accessible
    }
  } else {
    console.log('[gdocs] Sync icons disabled - skipping renderer registration');
  }
  
  // Listen for setting changes to show guidance when enabled
  await joplin.settings.onChange(async (event: { keys: string[] }) => {
    if (event.keys.includes('enableSyncIcons')) {
      const newValue = await joplin.settings.value('enableSyncIcons');
      if (newValue) {
        // User just enabled sync icons - show guidance
        await dialogs.showInfoDialog(joplin, {
          title: 'Sync Icons Enabled',
          message: 'Please restart Joplin to register the custom renderer.',
          details: 'After restart, go to View → Note list style and select "Default with sync status".',
          icon: '🔄',
        });
      }
    }
  });
} catch (e) {
  console.warn('[gdocs] Failed to register note list renderer:', e);
}
```

#### Settings Added for Renderer Control

In `src/services/settings.ts`:

```typescript
// Enable sync status icons in note list
[SETTING_KEYS.ENABLE_SYNC_ICONS]: {
  value: true,  // Default ON
  type: SettingItemType.Bool,
  section: SETTINGS_SECTION,
  public: true,
  label: 'Enable Sync Icons',
  description: 'Shows Google Docs sync icons in note list. Go to View → Note list style and select "Default with sync status".',
},
```

---

# Phase 6: Final Working Solution (Static Bundling)

After extensive debugging, we discovered that the approaches using `__non_webpack_require__` and copying `node_modules` to the jpl archive **do not work reliably** in Joplin's plugin sandbox. Here's why and what does work.

### Critical Findings

#### Finding 1: `__dirname` Points to Joplin Internals

When using `__dirname` inside a Joplin plugin, it does **not** point to the plugin's installation directory:

```
Expected: B:\JoplinProfile\cache\io.github.albertbaubledeem.joplin.google-docs\
Actual:   C:\Users\...\AppData\Local\Temp\...\resources\app.asar\services\plugins\
```

This breaks any approach using `path.join(__dirname, 'node_modules', ...)`.

#### Finding 2: Joplin Does Not Extract node_modules from JPL

Even when `node_modules` is correctly included in the `.jpl` archive at the root level, Joplin does **not** fully extract it to the cache directory. The plugin's `installationDir()` may point to a directory that doesn't contain the `node_modules` folder.

#### Finding 3: The Solution - Bundle Everything

The **only reliable approach** is to use **static imports** and let webpack bundle all dependencies directly into the JavaScript files.

### The Working Architecture

```mermaid
flowchart TB
    subgraph Source["Source Code"]
        TS[TypeScript with Static Imports]
    end
    
    subgraph Webpack["Webpack Bundling"]
        TS --> Bundle[Bundle Everything]
        Bundle --> Main[index.js - 525KB]
        Bundle --> Chunks[Code-split chunks]
    end
    
    subgraph JPL[".jpl Archive (639KB)"]
        Main --> Archive
        Chunks --> Archive
        Manifest[manifest.json] --> Archive
    end
    
    subgraph Runtime["Joplin Runtime"]
        Archive --> Load[Load Plugin]
        Load --> Execute[Execute - All deps bundled]
    end
```

### Key Code Changes

#### Static Imports in `src/services/auth.ts`

```typescript
/**
 * Authentication module using static imports
 * 
 * Uses static imports so webpack can bundle the dependencies directly.
 */

import * as fs from 'fs';
import * as path from 'path';
import { OAuth2Client } from 'google-auth-library';  // Static import!

export async function getAuthClient(installDir: string): Promise<OAuth2Client> {
  loadEnvFromFile(installDir);
  const { clientId, clientSecret, redirectUri } = getOAuthCredentials();
  const tokenPath = path.resolve(installDir, '.token.json');
  const tokens = JSON.parse(fs.readFileSync(tokenPath, 'utf8'));
  
  const auth = new OAuth2Client(clientId, clientSecret, redirectUri);
  auth.setCredentials(tokens);
  return auth;
}
```

#### Static Imports in `src/services/SyncContext.ts`

```typescript
import { getAuthClient } from './auth';
import { GoogleDocsProvider } from '../providers/GoogleDocsProvider';
import { docs_v1 } from 'googleapis/build/src/apis/docs';    // Static import!
import { drive_v3 } from 'googleapis/build/src/apis/drive';  // Static import!
import { storage_v1 } from 'googleapis/build/src/apis/storage';  // Static import!

export async function createSyncContext(
  installDir: string,
  dataDir: string
): Promise<SyncContext> {
  const auth = await getAuthClient(installDir);
  
  // Create API clients using static imports - webpack bundles these
  const drive = new drive_v3.Drive({ auth });
  const docs = new docs_v1.Docs({ auth });
  
  // Factory for additional APIs (e.g., storage)
  const google = {
    storage: (opts: { version: string; auth: any }) => {
      return new storage_v1.Storage({ auth: opts.auth });
    },
  };
  
  // ... rest of context creation
}
```

#### Static Imports in `src/services/oauthServer.ts`

```typescript
import * as http from 'http';
import * as fs from 'fs';
import * as path from 'path';
import * as url from 'url';
import { OAuth2Client } from 'google-auth-library';  // Static import!

export function generateAuthUrl(config: OAuthConfig): string {
  const oauth2Client = new OAuth2Client(
    config.clientId, 
    config.clientSecret, 
    redirectUri
  );
  return oauth2Client.generateAuthUrl({
    access_type: 'offline',
    scope: OAUTH_SCOPES,
    prompt: 'consent',
  });
}
```

### Webpack Configuration

The key insight is that **no externals are needed** for googleapis. Just handle Node.js built-in modules:

```javascript
// webpack.config.js
const pluginConfig = {
  entry: './src/index.ts',
  output: {
    filename: 'index.js',
    path: distDir,
    libraryTarget: 'commonjs2',
  },
  // Only externalize node: protocol modules
  externals: [
    function({ request }, callback) {
      if (request.startsWith('node:')) {
        const moduleName = request.slice(5);
        return callback(null, 'commonjs ' + moduleName);
      }
      callback();
    },
  ],
};
```

### No node_modules Copying

The `onBuildCompleted` function is simplified - no need to copy `node_modules`:

```javascript
function onBuildCompleted() {
  try {
    fs.removeSync(path.resolve(publishDir, 'index.js'));
    
    // All dependencies are bundled via static imports - no node_modules needed!
    console.info(chalk.cyan('All dependencies bundled via webpack'));
    
    createPluginArchive(distDir, pluginArchiveFilePath);
    createPluginInfo(manifestPath, pluginInfoFilePath, pluginArchiveFilePath);
    validatePackageJson();
  } catch (error) {
    console.error(chalk.red(error.message));
  }
}
```

### Bundle Size Comparison

| Approach | jpl Size | Works? |
|----------|----------|--------|
| `__non_webpack_require__` + node_modules copy | 5.1 MB | ❌ No |
| `__dirname`-based dynamic require | 5.1 MB | ❌ No |
| `installDir`-based dynamic require | 5.1 MB | ❌ No |
| **Static imports (bundled)** | **639 KB** | ✅ Yes |

### Why It Works

1. **Static imports** let webpack analyze and bundle only the used code from googleapis
2. Webpack's **tree-shaking** removes unused API definitions (googleapis has hundreds of APIs, we only use 3)
3. **Code splitting** creates optimal chunks (115.index.js, 288.index.js, 460.index.js)
4. No runtime module resolution needed - everything is bundled
5. Works in Joplin's sandboxed plugin environment

### Final jpl Contents

```
io.github.albertbaubledeem.joplin.google-docs.jpl (639KB)
├── 115.index.js           # Code-split chunk
├── 115.index.js.LICENSE.txt
├── 288.index.js           # Code-split chunk
├── 460.index.js           # Code-split chunk
├── index.js               # Main bundle (525KB)
├── index.js.LICENSE.txt
└── manifest.json          # Plugin metadata
```

---

## Lessons Learned

### What Worked Well

1. **Yeoman Template**: Provided correct webpack configuration base
2. **API Types**: Official `.d.ts` files prevented type errors
3. **Static Imports**: The only approach that actually works in Joplin's sandbox
4. **Tree-shaking**: Dramatically reduced bundle size (googleapis from ~184MB to <500KB used)

### What Did NOT Work

1. **`__non_webpack_require__`**: Generates require() calls that can't resolve in Joplin
2. **`__dirname`**: Points to Joplin internals, not plugin directory
3. **Copying node_modules to jpl**: Joplin doesn't extract them
4. **Webpack externals for googleapis**: Causes "exports is not defined" or module resolution errors

### Critical Lessons

1. **Joplin's Plugin Sandbox**: Has strict limitations - don't assume standard Node.js behavior
2. **Static Imports Only**: Dynamic `require()` with computed paths will fail
3. **Bundle Size**: Static imports + tree-shaking make large deps manageable
4. **Test with JPL**: Dev deployment (copying folders) may work when JPL installation fails

### Recommendations for Future Migrations

1. **Use Static Imports**: Always prefer static imports over dynamic require()
2. **Test JPL Installation**: Don't just test dev deployment - test actual JPL installation
3. **Check Console Carefully**: Errors like "exports is not defined" may come from other plugins
4. **Preserve Tokens**: Deploy scripts should backup/restore `.token.json`
5. **Expect Tree-shaking**: Even massive deps like googleapis can be bundled if imported correctly

---

## Final Architecture

### Build Pipeline

```mermaid
flowchart LR
    subgraph Source["Source Files"]
        TS[TypeScript]
        JSON[manifest.json]
        Assets[Assets]
    end
    
    subgraph Webpack["Webpack Build"]
        TS --> Compile[ts-loader]
        Compile --> Bundle[Bundle]
        JSON --> Copy[CopyPlugin]
        Assets --> Copy
    end
    
    subgraph Output["Output"]
        Bundle --> Dist[dist/index.js]
        Copy --> Dist2[dist/manifest.json]
        Dist --> JPL[.jpl Archive]
        Dist2 --> JPL
    end
    
    subgraph Deploy["Development Deploy"]
        Dist --> Plugin[Joplin plugins/]
        NodeMod[node_modules] --> Plugin
        Env[.env] --> Plugin
    end
```

### Runtime Architecture (Working Solution)

```mermaid
flowchart TB
    subgraph Joplin["Joplin App"]
        Loader[Plugin Loader]
    end
    
    subgraph Plugin["Plugin Bundle (639KB jpl)"]
        Entry[index.js]
        Chunks[Code-split chunks]
        Entry --> Commands[Commands]
        Entry --> Services[Services]
        Commands --> Converters[Converters]
        
        subgraph Bundled["Bundled Dependencies"]
            GAL[google-auth-library code]
            GAPI[googleapis code]
        end
    end
    
    Loader --> Entry
    Services --> Bundled
```

**Key Point:** All googleapis and google-auth-library code is bundled directly into the JavaScript files via webpack. No external node_modules at runtime.

### File Structure (Final)

```
plugin/
├── api/                      # Joplin API types (from template)
├── src/
│   ├── index.ts              # Entry point (static imports)
│   ├── manifest.json         # Plugin metadata
│   ├── commands/             # Command implementations
│   │   ├── authorize.ts
│   │   ├── bindNote.ts
│   │   ├── createFromNote.ts
│   │   ├── drivePickerDialog.ts
│   │   ├── exportNotebook.ts
│   │   ├── pullNote.ts
│   │   ├── pushNote.ts
│   │   ├── setupWizard.ts
│   │   └── toggleDebug.ts
│   ├── services/             # Business logic
│   │   ├── auth.ts           # Google auth (uses __non_webpack_require__)
│   │   ├── authErrorHandler.ts
│   │   ├── backgroundPoller.ts
│   │   ├── batchOperations.ts
│   │   ├── NoteOperations.ts
│   │   ├── oauthServer.ts
│   │   ├── settings.ts
│   │   ├── styledDialogs.ts
│   │   └── SyncContext.ts
│   ├── converters/           # Format conversion
│   │   ├── docs-to-ir.ts
│   │   ├── ir-to-docs.ts
│   │   ├── ir-to-md.ts
│   │   ├── md-to-ir.ts
│   │   └── types.ts
│   ├── providers/            # Document providers
│   │   ├── GoogleDocsProvider.ts
│   │   └── IDocumentProvider.ts
│   ├── imageHandler.ts       # GCS image upload
│   ├── mapping.ts            # Note-to-doc bindings
│   ├── noteListRenderer.ts   # Custom note list icons
│   └── poller.ts             # Drive change polling
├── dist/                     # Webpack output
├── publish/                  # .jpl archive
├── scripts/
│   └── deploy-wsl.sh         # Dev deployment
├── webpack.config.js         # Build config
├── tsconfig.json             # TypeScript config
├── plugin.config.json        # Extra scripts config
└── package.json              # Dependencies
```

---

## Appendix: Key Files Changed

### webpack.config.js Modifications

Key settings for the working solution:

```javascript
const pluginConfig = {
  entry: './src/index.ts',
  output: {
    filename: 'index.js',
    path: distDir,
    libraryTarget: 'commonjs2',  // Important for Joplin compatibility
  },
  // Only externalize node: protocol modules - googleapis is bundled!
  externals: [
    function({ request }, callback) {
      if (request.startsWith('node:')) {
        const moduleName = request.slice(5);
        return callback(null, 'commonjs ' + moduleName);
      }
      callback();
    },
  ],
};
```

**Important:** Do NOT add googleapis or google-auth-library to externals. Let webpack bundle them.

### Package.json Scripts

```json
{
  "scripts": {
    "dist": "webpack --env joplin-plugin-config=buildMain && webpack --env joplin-plugin-config=buildExtraScripts && webpack --env joplin-plugin-config=createArchive"
  }
}
```

### OAuth Scopes (oauthServer.ts)

```typescript
const OAUTH_SCOPES = [
  'https://www.googleapis.com/auth/drive.file',
  'https://www.googleapis.com/auth/documents',
  'https://www.googleapis.com/auth/devstorage.full_control',
];
```

---

## Appendix B: Summary of All Code Rewrites

This appendix provides a quick reference of all files that required significant rewrites during the migration.

### Files Requiring Complete Rewrites

| File | Reason | Key Change |
|------|--------|------------|
| `src/index.ts` | Entry point conversion | Dynamic → Static imports |
| `src/services/auth.ts` | googleapis loading | `require()` → `__non_webpack_require__()` |
| `scripts/deploy-wsl.sh` | Runtime dependencies | Added node_modules copy |

### Files Requiring Modifications

| File | Modification |
|------|--------------|
| `src/services/oauthServer.ts` | Added GCS scope |
| `src/services/settings.ts` | Added enableSyncIcons, gcsBucketName settings |
| `src/commands/pushNote.ts` | Updated to use async GCS bucket getter |
| `src/manifest.json` | Moved to src/, updated plugin ID |

### Files Copied from Template (No Modification)

| File/Directory | Purpose |
|----------------|---------|
| `api/` | Joplin API TypeScript definitions |
| `webpack.config.js` | Build configuration |
| `plugin.config.json` | Extra scripts config |

### Files Merged with Template

| File | Merged Content |
|------|----------------|
| `tsconfig.json` | Added `esModuleInterop: true` |
| `package.json` | Added webpack dependencies, updated scripts |

---

## Appendix C: Troubleshooting Reference

### Common Errors and Solutions

| Error | Cause | Solution |
|-------|-------|----------|
| `exports is not defined` | Webpack output format | Ensure `libraryTarget: 'commonjs2'` in webpack config |
| `Cannot find module 'googleapis'` | Dynamic require() fails in Joplin | Use **static imports**, not `__non_webpack_require__` |
| `Cannot find module '...\node_modules\google-auth-library'` | Joplin doesn't extract node_modules from jpl | Use **static imports** and let webpack bundle |
| `__dirname` points to wrong location | `__dirname` = Joplin internals, not plugin dir | Use `joplin.plugins.installationDir()` or static imports |
| `403 Insufficient Permission` (upload) | Missing GCS scope | Add `devstorage.full_control` scope, re-authorize |
| `403 Provided scope(s) not authorized` (ACL) | Wrong GCS scope | Use `full_control` not `read_write` |
| `Renderer not found` | Old setting in Joplin | Clear `notes.listRendererId` in settings.json |
| Lost tokens on redeploy | Deploy script deletes folder | Backup/restore `.token.json` in deploy script |
| Plugin loads but no commands | onStart failing silently | Check console for import errors, use static imports |

### Approaches That DO NOT Work

| Approach | Why It Fails |
|----------|--------------|
| `__non_webpack_require__(path)` | Computed paths can't resolve in Joplin's sandbox |
| `path.join(__dirname, 'node_modules', ...)` | `__dirname` points to Joplin's internals |
| `path.join(installDir, 'node_modules', ...)` | Joplin doesn't extract node_modules from jpl |
| Copying node_modules into jpl archive | Joplin doesn't extract them to cache |
| Webpack `externals` for googleapis | Causes "exports is not defined" or module not found |

### The Only Working Approach

Use **static imports** for all dependencies:

```typescript
// ✅ This works - webpack bundles it
import { OAuth2Client } from 'google-auth-library';
import { docs_v1 } from 'googleapis/build/src/apis/docs';

// ❌ This fails - dynamic require in Joplin sandbox
const { OAuth2Client } = require(path.join(installDir, 'node_modules', 'google-auth-library'));
```

