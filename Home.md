# Joplin Google Docs Sync

Welcome! This wiki documents the Joplin Google Docs Sync plugin architecture and implementation.

## Overview

The plugin enables bidirectional synchronization between Joplin notes and Google Docs, supporting:
- Single note ↔ single Google Doc sync
- Notebook ↔ multi-tab Google Doc sync (planned)
- Markdown formatting preservation
- Automatic pairing and import features

## Key Features

- **Pull**: Import Google Docs content into Joplin notes
- **Push**: Export Joplin notes to Google Docs with formatting
- **Auto-pair**: Automatically sync documents from a designated Drive folder
- **Import Dialog**: Browse and import existing Google Docs
- **Notebook Export**: Export entire notebooks as multi-tab documents (planned)

## Documentation Structure

- [[Architecture Overview]] - Plugin structure and design patterns
- [[GDrive Sync Research]] - Initial research on sync approaches
- [[GDocs Sync Design]] - Core sync architecture and flows
- [[Code Formatting Research]] - Markdown ↔ Google Docs formatting
- [[Drive Picker Implementation]] - Import dialog implementation
- [[Notebook Export Design]] - Multi-tab document sync plans

See the sidebar for navigation.