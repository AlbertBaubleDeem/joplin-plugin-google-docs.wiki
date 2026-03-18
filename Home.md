# Joplin Google Docs Sync

Welcome! This wiki documents the Joplin Google Docs Sync plugin architecture and implementation.

## Overview

The plugin enables bidirectional synchronization between Joplin notes and Google Docs, supporting:
- Single note ↔ single Google Doc sync
- Notebook ↔ multi-tab Google Doc sync (planned)
- Markdown formatting preservation, including **table roundtrip** (Markdown ↔ Google Docs)
- Automatic pairing and import features
- **Future: DOCX export support** (provider-agnostic architecture)

**Sync Mechanisms:**
- **Delta sync** - Efficient change detection via Google Drive Changes API (only processes changed items)
- **Optimistic concurrency** - Conflict-safe writes using `requiredRevisionId` checks

## Key Features

- **Pull**: Import Google Docs content into Joplin notes
- **Push**: Export Joplin notes to Google Docs with formatting (including tables)
- **Table roundtrip**: Markdown tables sync to Google Docs and back; multiline cells use `<br>` in Markdown
- **Auto-pair**: Automatically sync documents from a designated Drive folder
- **Import Dialog**: Browse and import existing Google Docs
- **Notebook Export**: Export entire notebooks as multi-tab documents (planned)

## Documentation Structure

### Architecture
- [[Architecture Overview]] - Joplin's architecture and plugin integration
- [[Provider Architecture]] - **NEW** Provider-agnostic design for multi-backend support

### Design & Research
- [[GDrive Sync Research]] - Initial research on sync approaches
- [[GDocs Sync Design]] - Core sync architecture and flows
- [[Code Formatting Research]] - Markdown ↔ Google Docs formatting

### Features
- [[Drive Picker Implementation]] - Import dialog implementation
- [[Notebook Export Design]] - Multi-tab document sync plans
- [[Table Roundtrip Implementation]] - Google Docs table API findings and roundtrip plan
- [[Known Issues]] - Known roundtrip fidelity issues and limitations

See the sidebar for navigation.
