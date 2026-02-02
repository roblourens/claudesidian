# Copilot Instructions for Opusidian

## Spec Files

The `spec/` directory contains the source of truth for this project:

- `spec/spec.md` - Complete product specification (features, UI, behavior)
- `spec/architecture.md` - Architecture principles and patterns
- `spec/wysiwyg.md` - Technical details for WYSIWYG markdown implementation

**Read these before starting work.** When you add features or make significant changes, update the relevant spec to keep it accurate.

## Code Style

- Never use `any` or unsafe casts - find or create proper types
- Follow established patterns in the codebase

## Architecture Rules

- **Never disable security settings** in BrowserWindow (sandbox, contextIsolation)
- All main↔renderer communication goes through typed IPC via preload contextBridge
- Keep renderer code Node.js-free (it runs in sandboxed Chromium)
- Features should be modular and self-contained (see architecture.md)

## Testing

- Add Playwright tests for new user-facing features
- Add unit tests for business logic
- Verify changes work before committing (Playwright, manual testing, or unit tests)

## Committing

Commit completed work with descriptive messages. Don't batch unrelated changes.