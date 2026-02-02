# Architecture Guidelines

This document describes the architectural principles and patterns for the codebase. It's intended to guide implementation decisions without prescribing specific file names or structures—those emerge organically during development.

---

## Core Principles

### 1. Modular by Default

Every feature should be a self-contained module. When adding a new capability:

- **Encapsulate it**: The feature lives in its own file(s) with clear boundaries
- **Minimize coupling**: It depends on internal APIs, not on other features directly
- **Export cleanly**: Other code interacts with it through a defined interface

**Why**: Adding a feature shouldn't require modifying existing feature code. The codebase stays maintainable as it grows.

### 2. Contribution Model

Think of features as "contributions" to the application—similar to how VS Code extensions contribute commands, views, and providers.

Each feature module:
- **Registers itself** with a central registry or initialization system
- **Declares what it provides** (commands, UI components, event handlers, etc.)
- **Consumes internal APIs** for common operations (file access, editor manipulation, IPC)

Example conceptual pattern:
```typescript
// A feature module exports a function that registers its contributions
export function activate(context: AppContext) {
  // Register commands this feature provides
  context.commands.register('myFeature.doThing', () => { ... });
  
  // Subscribe to events
  context.events.on('fileOpened', (file) => { ... });
  
  // Contribute UI elements
  context.sidebar.addPanel({ ... });
}
```

The specifics will vary, but the principle remains: features plug into the app through defined extension points, not by modifying core code.

### 3. Internal APIs Over Direct Dependencies

Build a set of internal APIs that features consume:

- **File system operations**: Read, write, watch files
- **Editor operations**: Insert text, get selection, apply formatting
- **UI primitives**: Show modals, notifications, panels
- **State management**: Access and modify application state
- **IPC abstraction**: Communicate between main and renderer processes

Features should use these APIs rather than directly importing low-level code. This:
- Makes features easier to test (mock the APIs)
- Allows implementation details to change without breaking features
- Creates natural seams in the codebase

### 4. Loose Coupling, High Cohesion

**Loose coupling**: Features don't import each other. They communicate through:
- Events/messages (one feature emits, another listens)
- Shared state (if needed, through state management API)
- The contribution registry

**High cohesion**: Everything related to a feature lives together. Don't scatter feature logic across multiple unrelated files.

---

## Electron Architecture

### Process Model

The application runs in two process contexts:

**Main Process**:
- Node.js environment with full system access
- Handles file system operations, window management, native menus
- Single instance shared across all windows

**Renderer Process**:
- Sandboxed browser environment (Chromium)
- Runs the UI (React/DOM manipulation, CodeMirror editor)
- No direct Node.js access (security boundary)

### IPC Communication

All communication between main and renderer goes through IPC with a defined protocol:

- **Preload script**: Bridges renderer to IPC, exposes safe API surface
- **Typed channels**: IPC messages are typed; define message shapes in shared types
- **Bidirectional**: Renderer can request data; main can push updates

Maintain strong typing on IPC. When adding new IPC channels:
1. Define the message types in a shared location
2. Implement handler in main process
3. Expose through preload bridge
4. Use from renderer through the bridge

### Security

- **Sandbox enabled**: Renderer is sandboxed (no Node.js access)
- **Context isolation enabled**: No prototype pollution between preload and renderer
- **No `nodeIntegration`**: Renderer cannot require Node modules
- Never disable these security settings in BrowserWindow options

---

## State Management

### Guiding Principles

- **Single source of truth**: Application state lives in one place, not scattered
- **Predictable updates**: State changes through defined actions/mutations
- **React to changes**: UI and features subscribe to state changes

### State Scope

Consider different scopes of state:

| Scope | Examples | Persistence |
|-------|----------|-------------|
| Session | Open tabs, panel visibility, scroll positions | No (lost on close) |
| Workspace | Recently opened files in this workspace | Per-workspace storage |
| User | Preferences, theme, font size | User-level storage |

---

## Adding a New Feature

When implementing a new feature, follow this mental checklist:

1. **Create a module**: New file(s) for the feature
2. **Define the interface**: What does this feature expose? What events does it emit?
3. **Use internal APIs**: Don't reinvent file access, editor manipulation, etc.
4. **Register contributions**: Hook into the app through extension points
5. **Add tests**: Unit tests for logic, integration tests for behavior
6. **Update documentation**: If it's user-facing, make sure it's in the spec

### Feature Independence

A well-designed feature:
- Can be "disabled" without breaking other features
- Doesn't require changes to unrelated code to function
- Has clear boundaries (you can point to "this is the search feature")

---

## Testing Strategy

Testing is a first-class concern. Every feature should be testable, and tests should run in CI.

### Unit Tests

Test individual functions and modules in isolation.

- **What to test**: Business logic, state transformations, utility functions
- **Mocking**: Mock internal APIs (file system, IPC, editor) to test in isolation
- **Runner**: Use a standard test runner (Jest, Vitest, or similar)
- **Location**: Tests live near the code they test (e.g., `feature.test.ts` alongside `feature.ts`)

### Integration Tests (Playwright)

Test the application as a whole—simulating real user interactions.

- **What to test**: User flows, feature interactions, UI behavior
- **Scope**: Launch the actual Electron app, interact via Playwright
- **Examples**:
  - Open a file, edit it, verify save works
  - Click a wikilink, verify navigation
  - Search for text, verify results appear

Integration tests should cover the critical paths users take.

### Ad-Hoc Manual Testing

Not everything can be automated upfront. During development:

- **Playwright CLI**: Use Playwright's interactive mode to explore the app
- **Playwright MCP**: Use the MCP tool to take screenshots, click elements, verify state
- **Visual inspection**: Look at the app. Does it look right? Feel right?

When you find issues through manual testing, consider whether they warrant a new automated test.

### Testing Principles

- **Write tests as you go**: Don't save testing for "later"
- **Test behavior, not implementation**: Tests should pass even if internals change
- **Keep tests fast**: Slow tests don't get run
- **Tests are documentation**: Reading tests should explain what the feature does

---

## Refactoring is Expected

As features are added, complexity grows. At some point, the current structure may feel strained—adding the next feature starts to feel like a hack, or you're working around the architecture instead of with it.

**This is normal. Refactoring is not just allowed, it's encouraged.**

### When to Refactor

- You're about to add a feature and realize it doesn't fit cleanly
- You're copy-pasting code because the abstraction doesn't exist yet
- A "simple change" requires touching many unrelated files
- The code is correct but hard to understand or extend

### How to Refactor

1. **Pause and assess**: Before hacking in a feature, consider if restructuring would help
2. **Make it work, then make it right**: It's OK to prototype messily, then clean up
3. **Incremental changes**: Refactor in small, testable steps when possible
4. **Tests give confidence**: Good test coverage lets you refactor boldly
5. **Update the architecture**: If patterns change significantly, update this doc

### Don't Be Afraid to Reorganize

Moving files, renaming modules, introducing new abstractions, collapsing unnecessary layers—all of this is fair game. The goal is a codebase that remains pleasant to work in as it grows. A little refactoring now prevents a lot of pain later.

---

## Build and Development

### Development Workflow

1. **Quick iteration**: Fast rebuild on change, hot reload where possible
2. **Type checking**: TypeScript catches errors before runtime
3. **Linting**: Consistent code style, catch common mistakes
4. **Test before commit**: Run tests locally; CI will run them too

### Production Build

- **Bundled and optimized**: Renderer code is bundled, minified
- **Cross-platform**: Builds for macOS, Windows, Linux
- **Signed and notarized**: For distribution (macOS requires notarization)

---

## Summary

| Principle | Practice |
|-----------|----------|
| Modular | Features are self-contained modules |
| Extensible | Features register contributions, use internal APIs |
| Tested | Unit tests, integration tests, manual verification |
| Secure | Sandboxed renderer, typed IPC, no Node in renderer |
| Maintainable | Clear boundaries, loose coupling, good tests |
| Evolvable | Refactor when the structure no longer serves you |

The goal is a codebase where adding a feature feels like plugging in a new component, not performing surgery on existing code.
