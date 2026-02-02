# WYSIWYG Markdown Implementation

The WYSIWYG markdown editing is implemented in `src/renderer/editor/extensions/wysiwygMarkdown.ts`.

## Core Mechanism

1. **ViewPlugin**: A CodeMirror `ViewPlugin` that rebuilds decorations on:
   - `docChanged` - user types
   - `selectionSet` - cursor moves
   - `viewportChanged` - user scrolls

2. **Syntax Tree**: Uses `syntaxTree()` from `@codemirror/language` to parse markdown and find formatting nodes like `StrongEmphasis`, `Emphasis`, `InlineCode`, `ATXHeading1`, `TaskMarker`, etc.

3. **Decorations**:
   - `Decoration.replace({})` - Hides syntax markers (e.g., `**`)
   - `Decoration.mark({ class: '...' })` - Applies CSS classes to content
   - `Decoration.replace({ widget: ... })` - Replaces content with widgets (checkboxes)

4. **Cursor Detection**: Before hiding markers, we check if the cursor is inside the formatted range:

```typescript
function isSelectionInRange(view: EditorView, from: number, to: number): boolean {
  return view.state.selection.ranges.some(
    range => range.from <= to && range.to >= from
  );
}
```

If cursor is inside, markers are shown; if outside, markers are hidden.

## Supported Formatting

| Markdown | Node Type | Behavior |
|----------|-----------|----------|
| `**bold**` | `StrongEmphasis` | Hide `**`, apply bold class |
| `*italic*` | `Emphasis` | Hide `*`, apply italic class |
| `` `code` `` | `InlineCode` | Hide backticks, apply code class |
| `~~strike~~` | `Strikethrough` | Hide `~~`, apply strikethrough |
| `# Header` | `ATXHeading1-6` | Hide `#`, apply header size class |
| `- [ ]` / `- [x]` | `TaskMarker` | Replace with checkbox widget |
| `![alt](path)` | `Image` | Replace with inline image widget |

## Inline Image Widget

Images are rendered inline when the cursor is not on that line.

### Image Widget Implementation

The `ImageWidget` class extends `WidgetType`:

```typescript
class ImageWidget extends WidgetType {
  constructor(
    readonly src: string,      // The image path from markdown
    readonly alt: string,      // Alt text
    readonly resolvedUrl: string  // Full resolved URL for loading
  ) { super(); }
  
  toDOM(): HTMLElement {
    const container = document.createElement('div');
    container.className = 'cm-image-widget';
    
    const img = document.createElement('img');
    img.src = this.resolvedUrl;
    img.alt = this.alt;
    img.style.maxHeight = '400px';
    
    img.onerror = () => {
      container.innerHTML = '⚠️ Failed to load: ' + this.src;
      container.className = 'cm-image-error';
    };
    
    container.appendChild(img);
    return container;
  }
}
```

### Path Resolution

Image paths in markdown are resolved relative to the workspace:

1. Absolute paths: Used as-is
2. Relative paths: Resolved from workspace root
3. The resolved path is converted to a `file://` URL for loading in the renderer

### Image Pasting

When the user pastes an image from the clipboard:

1. **Intercept paste event**: Check `clipboardData.items` for image types
2. **Extract image blob**: Get the image data as a Blob
3. **Save to workspace**: 
   - Create `assets/` folder in workspace root if it doesn't exist
   - Generate filename: `image-{timestamp}.png` (or `.jpg` based on mime type)
   - Write blob to file via IPC to main process
4. **Insert markdown**: Insert `![](assets/image-{timestamp}.png)` at cursor position

```typescript
// Paste handler pseudocode
editor.dom.addEventListener('paste', async (e: ClipboardEvent) => {
  const items = e.clipboardData?.items;
  for (const item of items) {
    if (item.type.startsWith('image/')) {
      e.preventDefault();
      const blob = item.getAsFile();
      const filename = `image-${Date.now()}.png`;
      const path = `assets/${filename}`;
      
      await ipc.saveImage(workspacePath, path, blob);
      
      const markdown = `![](${path})`;
      view.dispatch(view.state.replaceSelection(markdown));
      return;
    }
  }
});
```

### Image Drag and Drop

Similar to pasting:

1. Intercept `drop` event on editor
2. Check for image files in `dataTransfer.files`
3. If from outside workspace: Copy to `assets/` folder
4. If from inside workspace: Use relative path directly
5. Insert markdown at drop position

## Checkbox Widget

The `CheckboxWidget` class extends `WidgetType`:

```typescript
class CheckboxWidget extends WidgetType {
  constructor(readonly checked: boolean) { super(); }
  
  toDOM(view: EditorView): HTMLElement {
    // Create <span> styled as checkbox
    // On click, find the line and toggle [ ] ↔ [x]
  }
}
```

Click handling finds the line, matches the `[ ]` or `[x]` pattern, and dispatches a transaction to toggle it.

## Checkbox Toggle Keybinding

`Cmd+L` (Mod+L) cycles the current line between plain bullet, unchecked, and checked states. After toggling, the cursor is moved to the end of the checkbox/bullet prefix so typing continues immediately after the marker.

## Adding New Formatting

To add support for new markdown syntax:

1. Identify the Lezer node name (use `syntaxTree(state).iterate()` to explore)
2. Add entry to `FORMATTING_CONFIG` for simple mark/hide cases
3. Or add a new condition in `processNode()` for complex cases
4. Add CSS classes to `wysiwygTheme`

## Extension System

The foundation for a plugin system exists in `src/renderer/editor/extensions/index.ts`.

### Current State

The `ExtensionRegistry` class allows registering CodeMirror extensions with metadata:

```typescript
interface RegisteredExtension {
  info: ExtensionInfo;  // id, name, description, version, enabled
  create: () => Extension;
}
```

This is not yet wired up to persistence or UI. It's a placeholder for future expansion.

### Future Plugin Architecture

Planned approach (not implemented):

1. Plugins would be loaded from a `plugins/` directory
2. Each plugin exports a manifest and factory function
3. Plugins can provide:
   - CodeMirror extensions
   - Commands (for command palette)
   - Settings
   - Custom syntax (via Lezer markdown extensions)
