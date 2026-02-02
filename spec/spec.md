# Opusidian Product Specification

A markdown-based note-taking application with WYSIWYG editing, tag-based organization, and wikilink navigation. Notes are stored as plain markdown files on the local filesystem.

---

## Table of Contents

1. [Overview](#overview)
2. [Application Shell](#application-shell)
3. [File Management](#file-management)
4. [Editor](#editor)
5. [Navigation & Linking](#navigation--linking)
6. [Search](#search)
7. [Tags](#tags)
8. [Tab System](#tab-system)
9. [Image Handling](#image-handling)
10. [Settings & Preferences](#settings--preferences)
11. [Visual Design](#visual-design)
12. [Platform Behaviors](#platform-behaviors)
13. [Accessibility](#accessibility)
14. [Error Handling](#error-handling)

---

## 1. Overview

### Core Principles

- **Plain files**: Notes are standard markdown files on the local filesystem
- **WYSIWYG editing**: Markdown syntax is hidden when not editing that specific line
- **Linked thinking**: Wikilinks and tags connect notes together
- **Local-first**: All data stays on the user's machine, no cloud sync

### Application Name

"Opusidian"

### Technology Stack

- Electron desktop application
- Renderer uses web technologies (HTML/CSS/JavaScript)
- CodeMirror 6 for text editing

---

## 2. Application Shell

### Window

#### Title Bar
- Native window title bar with standard window controls (close, minimize, maximize/zoom)
- Window title shows: "Opusidian" (does not change based on active file)

#### Window Behavior
- **Minimum size**: 600×400 pixels
- **Default size**: 1200×800 pixels (or last saved size)
- **Position persistence**: Window position and size are saved on close and restored on launch

#### Application Icon
- Custom application icon displayed in:
  - macOS Dock
  - Windows/Linux taskbar
  - Window title bar (where applicable)
  - Application switcher

### Three-Panel Layout

```
┌─────────────────────────────────────────────────────────────────┐
│                         Title Bar                                │
├──────────────┬────────────────────────────────┬─────────────────┤
│              │           Tab Bar              │                 │
│    Left      ├────────────────────────────────┤     Right       │
│   Sidebar    │                                │    Sidebar      │
│   (240px)    │         Main Editor            │    (200px)      │
│              │                                │                 │
│              │                                │                 │
└──────────────┴────────────────────────────────┴─────────────────┘
```

- **Left Sidebar**: File explorer and workspace search (240px fixed width)
- **Main Content Area**: Editor, image viewer, or tag view with tab bar above
- **Right Sidebar**: Tag browser (200px fixed width)

### Drag Regions (macOS)
- The sidebar header area (containing workspace name) functions as a window drag region
- Users can click and drag this area to move the window

---

## 3. File Management

### Workspace Concept

A workspace is a folder on the filesystem that contains the user's notes. Only one workspace can be open at a time.

#### Opening a Workspace
- **Menu**: File → Open Folder
- **Keyboard**: Cmd+Shift+O (macOS) / Ctrl+Shift+O (Windows/Linux)
- **UI**: Click "Open Folder" button in sidebar when no workspace is open
- Opens a native folder picker dialog
- After selection, the folder becomes the workspace root

#### Workspace Persistence
- The last opened workspace path is saved
- On app launch, automatically reopen the previous workspace if it still exists
- If the previous workspace no longer exists, show the empty state

### Left Sidebar - File Explorer

#### Header Section
Contains:
- **Workspace name**: Shows the folder name (truncated with ellipsis if too long)
- **Toolbar buttons** (left to right):
  - New File button (document icon with plus)
  - New Folder button (folder icon with plus)
  - Daily Note button (calendar icon)
- **View toggle**: Switch between Explorer and Search views

#### File Tree

##### Display
- Hierarchical tree view of workspace contents
- Files show with icons based on type:
  - Markdown files: "M" icon
  - Image files: Picture icon
  - Text/data files: Document icon
- Folders show with folder icon
- Currently open file is highlighted with accent background

##### Visible File Types
- Markdown: `.md`, `.markdown`
- Text: `.txt`
- Data: `.json`, `.yaml`, `.yml`
- Images: `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.svg`, `.bmp`, `.ico`

##### Hidden Items
- Hidden directories (starting with `.`)
- `node_modules/`
- `__pycache__/`
- Other common development artifacts

##### Tree Behavior
- **Single click on file**: Opens the file in the editor (reuses tab if already open)
- **Single click on folder**: Expands or collapses the folder
- Folders are collapsed by default
- Folder contents are loaded lazily (on first expand)
- Expansion state is NOT persisted across sessions

##### Sorting
- Folders appear before files
- Items sorted alphabetically (case-insensitive) within their group

#### File Explorer Context Menu

Right-clicking a file or folder shows a context menu:

##### On a File:
| Menu Item | Action |
|-----------|--------|
| Open | Opens the file in editor |
| Rename | Enters inline rename mode |
| Delete | Deletes the file (with confirmation) |
| Reveal in Finder/Explorer | Opens the containing folder in the system file manager |
| Copy Path | Copies the full file path to clipboard |
| Copy Relative Path | Copies the workspace-relative path to clipboard |

##### On a Folder:
| Menu Item | Action |
|-----------|--------|
| New File | Creates a new file in this folder |
| New Folder | Creates a new subfolder |
| Rename | Enters inline rename mode |
| Delete | Deletes the folder and contents (with confirmation) |
| Reveal in Finder/Explorer | Opens the folder in the system file manager |
| Copy Path | Copies the full path to clipboard |

##### On Empty Space in Sidebar:
| Menu Item | Action |
|-----------|--------|
| New File | Creates a new file in workspace root |
| New Folder | Creates a new folder in workspace root |
| Refresh | Reloads the file tree |

#### Inline Rename

When renaming:
- The filename becomes an editable text field
- The name (without extension) is selected by default
- **Enter**: Confirms the rename
- **Escape**: Cancels the rename
- **Click outside**: Confirms the rename
- If the new name is empty or invalid, rename is cancelled
- If a file with the new name already exists, show error message

#### Creating New Files

##### Via Menu/Keyboard (Cmd+N)
- Creates a new untitled tab in the editor
- Tab shows as "Untitled"
- File does not exist on disk until saved

##### Via Sidebar "New File" Button or Context Menu
- Creates a new file in the selected folder (or workspace root)
- File is created with name "Untitled.md"
- If "Untitled.md" exists, uses "Untitled 1.md", "Untitled 2.md", etc.
- File is created on disk immediately
- File is opened in editor
- Name enters inline rename mode

#### Creating New Folders

##### Via Sidebar "New Folder" Button or Context Menu
- Creates a new folder in the selected location
- Folder is created with name "New Folder"
- If exists, uses "New Folder 1", "New Folder 2", etc.
- Folder is created on disk immediately
- Name enters inline rename mode

#### Deleting Files and Folders

##### Confirmation Dialog
When deleting, show a modal dialog:
- **Title**: "Delete [filename]?" or "Delete folder [foldername]?"
- **Message for files**: "This will move the file to Trash."
- **Message for folders**: "This will move the folder and all its contents to Trash."
- **Buttons**: "Cancel" (default focus) | "Move to Trash"

##### Behavior
- Files/folders are moved to system trash (not permanently deleted)
- If the deleted file is open in a tab, the tab is closed
- If deleting a folder, all tabs for files in that folder are closed
- The file tree refreshes to reflect the change

#### Drag and Drop in File Explorer

##### Dragging Files
- Files can be dragged to reorder or move into folders
- Visual indicator shows the drop target:
  - Highlight on folder when hovering to drop inside
  - Line between items when dropping to reorder
- Cannot drop a folder into itself or its children

##### Dropping Files from Outside
- Dragging files from Finder/Explorer into the sidebar copies them to the workspace
- If dropped on a folder, files go in that folder
- If dropped in empty space, files go to workspace root

### File Operations via Menu

#### File Menu
| Menu Item | Shortcut (macOS) | Shortcut (Win/Linux) | Action |
|-----------|------------------|----------------------|--------|
| New File | Cmd+N | Ctrl+N | Creates new untitled tab |
| New Window | Cmd+Shift+N | Ctrl+Shift+N | Opens a new application window |
| Open File | Cmd+O | Ctrl+O | Opens file picker dialog |
| Open Folder | Cmd+Shift+O | Ctrl+Shift+O | Opens folder picker dialog |
| Save | Cmd+S | Ctrl+S | Saves current file |
| Save As | Cmd+Shift+S | Ctrl+Shift+S | Opens save dialog |
| Close Tab | Cmd+W | Ctrl+W | Closes current tab |
| Close Window | Cmd+Shift+W | Ctrl+Shift+W | Closes the window |
| Preferences | Cmd+, | Ctrl+, | Opens settings (Windows/Linux only in File menu) |

### Auto-Save

- Files are automatically saved after 1 second of inactivity
- Only applies to files that exist on disk (have been saved at least once)
- Does not apply to:
  - Untitled (new, never-saved) files
  - Virtual documents (tag views)
- Dirty indicator in tab clears when save completes

---

## 4. Editor

### WYSIWYG Markdown Editing

The editor provides a hybrid experience:
- When the cursor is NOT on a line, formatted text is displayed with markdown syntax hidden
- When the cursor IS on a line, the raw markdown syntax is revealed for editing
- This applies per-line for most formatting

### Text Editing Basics

#### Standard Operations
All standard text editing operations work as expected:
- **Select all**: Cmd+A / Ctrl+A
- **Cut**: Cmd+X / Ctrl+X
- **Copy**: Cmd+C / Ctrl+C
- **Paste**: Cmd+V / Ctrl+V
- **Undo**: Cmd+Z / Ctrl+Z
- **Redo**: Cmd+Shift+Z / Ctrl+Shift+Z (also Cmd+Y / Ctrl+Y)

#### Cursor Movement
| Action | macOS | Windows/Linux |
|--------|-------|---------------|
| Move left/right | ← → | ← → |
| Move up/down | ↑ ↓ | ↑ ↓ |
| Word left | Option+← | Ctrl+← |
| Word right | Option+→ | Ctrl+→ |
| Line start | Cmd+← | Home |
| Line end | Cmd+→ | End |
| Document start | Cmd+↑ | Ctrl+Home |
| Document end | Cmd+↓ | Ctrl+End |
| Page up | Page Up / Fn+↑ | Page Up |
| Page down | Page Down / Fn+↓ | Page Down |

#### Selection
- Hold Shift while moving to extend selection
- **Double-click**: Selects word
- **Triple-click**: Selects line
- **Cmd+A / Ctrl+A**: Selects all

#### Deletion
| Action | macOS | Windows/Linux |
|--------|-------|---------------|
| Delete character left | Backspace | Backspace |
| Delete character right | Delete / Fn+Backspace | Delete |
| Delete word left | Option+Backspace | Ctrl+Backspace |
| Delete word right | Option+Delete | Ctrl+Delete |
| Delete to line start | Cmd+Backspace | - |
| Delete to line end | Ctrl+K | - |

### Markdown Formatting

#### Supported Syntax & Display

| Syntax | Display (cursor away) | Display (cursor on line) |
|--------|----------------------|--------------------------|
| `**bold**` | **bold** (markers hidden) | `**bold**` |
| `*italic*` | *italic* (markers hidden) | `*italic*` |
| `***bold italic***` | ***bold italic*** (markers hidden) | `***bold italic***` |
| `` `code` `` | `code` styled (markers hidden) | `` `code` `` |
| `~~strikethrough~~` | ~~strikethrough~~ (markers hidden) | `~~strikethrough~~` |
| `# Heading 1` | Large heading text | `# Heading 1` |
| `## Heading 2` | Medium-large heading | `## Heading 2` |
| ... through `###### Heading 6` | Progressively smaller | Raw syntax shown |
| `- [ ] unchecked` | ☐ unchecked | `- [ ] unchecked` |
| `- [x] checked` | ☑ checked | `- [x] checked` |
| `![alt](path)` | Image displayed | `![alt](path)` |
| `[[wikilink]]` | Styled clickable link | `[[wikilink]]` |
| `#tag` | Styled clickable tag | `#tag` |

#### Formatting Keyboard Shortcuts

| Action | macOS | Windows/Linux |
|--------|-------|---------------|
| Bold | Cmd+B | Ctrl+B |
| Italic | Cmd+I | Ctrl+I |
| Inline Code | Cmd+E | Ctrl+E |
| Strikethrough | Cmd+Shift+S | Ctrl+Shift+S |
| Toggle checkbox | Cmd+L | Ctrl+L |

##### Bold (Cmd+B)
- **With selection**: Wraps selection in `**` markers
- **Without selection**: Inserts `****` and places cursor in middle
- **On already bold text**: Removes the `**` markers (toggles off)

##### Italic (Cmd+I)
- **With selection**: Wraps selection in `*` markers
- **Without selection**: Inserts `**` and places cursor in middle
- **On already italic text**: Removes the `*` markers (toggles off)

##### Inline Code (Cmd+E)
- **With selection**: Wraps selection in backticks
- **Without selection**: Inserts two backticks and places cursor in middle
- **On already code text**: Removes the backticks (toggles off)

##### Strikethrough (Cmd+Shift+S)
- **With selection**: Wraps selection in `~~` markers
- **Without selection**: Inserts `~~~~` and places cursor in middle
- **On already strikethrough text**: Removes the `~~` markers (toggles off)

##### Toggle Checkbox (Cmd+L)
Cycles the current line through states:
1. Plain text or bullet (`- item`) → Unchecked checkbox (`- [ ] item`)
2. Unchecked checkbox (`- [ ] item`) → Checked checkbox (`- [x] item`)
3. Checked checkbox (`- [x] item`) → Unchecked checkbox (`- [ ] item`)

Cursor is positioned after the checkbox prefix.

### Checkboxes

- Rendered as interactive checkbox widgets when cursor is not on line
- **Click checkbox**: Toggles between checked and unchecked
- Updates the underlying `[ ]` / `[x]` in the document

### Lists

#### Bullet Lists
- Start a line with `- `, `* `, or `+ ` followed by space
- **Enter at end of list item**: Creates new list item on next line
- **Enter on empty list item**: Exits list (removes the bullet)
- **Tab at start of list item**: Indents the item (nested list)
- **Shift+Tab at start of list item**: Outdents the item

#### Numbered Lists
- Start a line with `1. ` (or any number followed by `. `)
- Same Enter/Tab behavior as bullet lists
- Numbers do not auto-increment (future enhancement)

### Code Blocks

#### Fenced Code Blocks
~~~
```javascript
const x = 1;
```
~~~

- Display with syntax highlighting based on language tag
- Monospace font
- Slightly different background color
- Cursor inside shows raw markdown including fences

### Blockquotes

- Start line with `> `
- Displayed with left border and slight indent
- Multiple `>` for nested quotes

### Horizontal Rules

- `---`, `***`, or `___` on a line by itself
- Displayed as a horizontal line across the editor

### Links

#### Markdown Links
`[display text](url)`
- When cursor is away: Shows "display text" as clickable link
- When cursor is on line: Shows raw markdown
- Cmd+Click / Ctrl+Click: Opens URL in default browser

#### Wikilinks
See [Navigation & Linking](#navigation--linking) section.

### Images

#### Inline Images
`![alt text](path/to/image.png)`

When cursor is away from line:
- Image is displayed inline in the editor
- Maximum display height: 400px
- Images scale proportionally

When cursor is on line:
- Raw markdown syntax is shown

#### Image Pasting

When pasting an image from clipboard:
1. Image is saved to `assets/` folder in workspace root
2. If `assets/` doesn't exist, it's created
3. Filename is timestamp-based: `image-{timestamp}.png`
4. Markdown syntax is inserted: `![](assets/image-{timestamp}.png)`

#### Drag and Drop Images

Dragging an image file into the editor:
1. If from outside workspace: Copied to `assets/` folder
2. If from inside workspace: Uses relative path
3. Markdown image syntax is inserted at drop position

### Find in File

#### Activation
- **Cmd+F / Ctrl+F**: Opens find widget
- Only available in regular file editor (not image viewer or tag views)

#### Find Widget Appearance
- Floats in top-right corner of editor
- Does not obscure content (editor scrolls if needed)

#### Find Widget Layout
```
┌────────────────────────────────────────────────────────────┐
│ [Search input............] [Aa][ab][.*] 3 of 12 [↑][↓][×] │
└────────────────────────────────────────────────────────────┘
```

#### Search Options (Toggles)
- **Aa**: Case sensitive matching
- **ab**: Whole word matching
- **.\***: Regular expression mode

#### Navigation
- **Enter** or **↓ button**: Go to next match
- **Shift+Enter** or **↑ button**: Go to previous match
- Match count updates as you type
- Editor scrolls to show current match

#### Match Highlighting
- Current match: Bright highlight (yellow/orange)
- Other matches: Subtle highlight
- Highlighting clears when widget closes

#### Closing
- **Escape**: Closes widget
- **× button**: Closes widget
- Clicking outside does NOT close widget (allows editing while searching)

### Find and Replace

#### Activation
- **Cmd+H / Ctrl+H**: Opens find widget with replace field

#### Replace Widget Layout
```
┌────────────────────────────────────────────────────────────┐
│ [Search input............] [Aa][ab][.*] 3 of 12 [↑][↓][×] │
│ [Replace input...........] [Replace][Replace All]         │
└────────────────────────────────────────────────────────────┘
```

#### Actions
- **Replace**: Replaces current match and moves to next
- **Replace All**: Replaces all matches in document
- Replacement respects regex capture groups in regex mode

---

## 5. Navigation & Linking

### Wikilinks

#### Syntax
- `[[note name]]` - Basic link to another note
- `[[note name|display text]]` - Link with custom display text
- `[[note name#heading]]` - Link to specific heading in a note
- `[[note name#heading|custom text]]` - Heading link with display text

#### Display
- When cursor away: Styled as blue underlined link
- When cursor on line: Raw `[[...]]` syntax visible
- Hover: Pointer cursor, underline becomes solid

#### Navigation

**Clicking a wikilink**:
1. **If target note exists**: Opens in new tab (or switches to existing tab)
2. **If target note does not exist**: Creates new file with that name
   - File created in workspace root
   - File contains `# Note Name` as first line
   - Opens in new tab

**Note discovery**:
- Matches are case-insensitive
- `.md` extension is optional in link syntax
- Searches entire workspace for matching filename

#### Heading Links
When link includes `#heading`:
- Opens/focuses the note
- Scrolls to the first heading that matches (case-insensitive)
- If heading not found, opens file at top

### Quick Open (Go to File)

#### Activation
- **Cmd+P / Ctrl+P**: Opens quick open palette

#### Quick Open UI
```
┌──────────────────────────────────────────────┐
│ [Search files by name.....................]  │
├──────────────────────────────────────────────┤
│ 📄 notes/meeting-notes.md                    │
│ 📄 projects/project-ideas.md                 │
│ 📄 daily/2024-01-15.md                       │
│ ...                                          │
└──────────────────────────────────────────────┘
```

#### Behavior
- Shows list of all files in workspace
- Typing filters by filename (fuzzy matching)
- **Arrow keys**: Navigate list
- **Enter**: Opens selected file
- **Escape**: Closes palette
- Recently opened files appear first
- Shows relative path for disambiguation

### Go to Line

#### Activation
- **Ctrl+G / Ctrl+G**: Opens go to line dialog

#### Dialog
- Simple input field: "Go to line:"
- Enter a number and press Enter
- Scrolls editor to that line and places cursor there

---

## 6. Search

### Workspace Search (Left Sidebar)

#### Activation
- **Cmd+Shift+F / Ctrl+Shift+F**: Opens search view
- Click search icon in sidebar toolbar

#### Search UI
```
┌─────────────────────────────────────────┐
│ [Search query......................] 🔍 │
│ [Aa] [.*]                               │
├─────────────────────────────────────────┤
│ ▼ notes/meeting.md (3 matches)          │
│   Line 12: ...discussed the #project... │
│   Line 24: ...next #meeting scheduled...│
│   Line 45: ...action items from #...    │
│ ▼ projects/ideas.md (2 matches)         │
│   Line 8: ...related to the #project... │
│   Line 15: ...#brainstorm session...    │
└─────────────────────────────────────────┘
```

#### Search Options
- **Aa**: Case-sensitive toggle
- **.\***: Regular expression toggle

#### Behavior
- Search is debounced (300ms delay after typing stops)
- Results grouped by file
- Each result shows:
  - Line number
  - Text excerpt with match highlighted
  - Context: ~20 chars before, ~40 chars after
- File groups are collapsible
- First 10 file groups auto-expanded

#### Navigation
- Click a result to:
  - Open the file (or switch to existing tab)
  - Scroll to and highlight the matching line

### Clearing Search
- **× button** in search input: Clears query
- Clearing query shows empty state

---

## 7. Tags

### Tag Syntax

Valid tags:
- Start with `#` followed by a letter
- Can contain: letters, numbers, hyphens (`-`), underscores (`_`), slashes (`/`)
- Examples: `#todo`, `#work-notes`, `#project_v2`

Invalid tags (NOT recognized as tags):
- `#123` - Numbers after `#` (would conflict with heading)
- `# heading` - Space after `#` (is a markdown heading)
- `#` - Just a hash alone
- `#/foo` - Cannot start with slash
- `#foo/` - Cannot end with slash

### Nested (Hierarchical) Tags

Tags can be nested using slashes to create hierarchies:

#### Syntax
- `#parent/child` - Two-level tag
- `#parent/child/grandchild` - Three-level tag (and so on)
- Examples: `#project/website`, `#work/meetings/standup`, `#reading/books/fiction`

#### Behavior

**Individual Tag Pages:**
- Clicking `#project/website` opens a tag view showing only paragraphs with that exact tag

**Parent Tag Aggregation:**
- Clicking `#project` (the parent) opens a tag view showing ALL paragraphs that have:
  - `#project` itself
  - `#project/website`
  - `#project/api`
  - Any tag starting with `#project/`

#### Tag Sidebar Display

Nested tags are displayed hierarchically in the right sidebar:

```
Tags
├── #project (5)
│   ├── /website (2)
│   └── /api (3)
├── #todo (12)
└── #work (8)
    ├── /meetings (4)
    │   └── /standup (2)
    └── /tasks (4)
```

- Parent tags show their total count (including all children)
- Child tags can be expanded/collapsed
- Clicking a parent shows aggregated results
- Clicking a child shows only that specific tag's results

### Tag Display in Editor

- Styled with purple color
- Clickable (pointer cursor on hover)
- Click opens a tag view

### Right Sidebar - Tag Browser

#### Header
- "Tags" label
- Refresh button (↻) to rebuild tag index

#### Tag List
- Shows all unique tags in workspace
- Each tag shows:
  - Tag name (e.g., "#project")
  - Count of paragraphs containing it
- Sorted alphabetically
- Click tag to open tag view

#### Tag Index
- Built when workspace is opened
- Updated incrementally when files change
- Only indexes markdown files

### Tag Views (Virtual Documents)

#### Opening
- Click a tag anywhere (editor or sidebar)
- Opens in a new tab (or reuses existing tab for same tag)

#### Tab Display
- Tab title shows the tag: "#javascript"

#### Tag View Layout
```
┌─────────────────────────────────────────────────┐
│ # Tag: javascript                               │
├─────────────────────────────────────────────────┤
│ ┌─────────────────────────────────────────────┐ │
│ │ notes/js-tips.md:12                         │ │
│ ├─────────────────────────────────────────────┤ │
│ │ Use #javascript arrow functions for         │ │
│ │ cleaner syntax in callbacks.                │ │
│ └─────────────────────────────────────────────┘ │
│ ┌─────────────────────────────────────────────┐ │
│ │ projects/web-app.md:45                      │ │
│ ├─────────────────────────────────────────────┤ │
│ │ The frontend uses #javascript and React.   │ │
│ └─────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────┘
```

#### Paragraph Widgets

Each paragraph containing the tag is shown in a widget:
- **Header bar**: 
  - Filename (clickable - opens source file)
  - Line number
- **Content area**: Editable mini-editor with the paragraph

#### Editing in Tag Views
- Paragraphs are fully editable
- Changes save back to the source file
- Changes are debounced (500ms)
- Changes sync to:
  - Any open tabs for that file
  - Other tag views showing the same paragraph
- Focus leaving a paragraph triggers immediate save

#### Navigation
- Click filename in widget header:
  - Opens/switches to the source file
  - Scrolls to the paragraph's location

### Tag Autocomplete

#### Trigger
- Type `#` followed by at least one letter
- Brief delay before showing (debounced)

#### Autocomplete Popup
- Shows existing tags matching the typed prefix
- Sorted by usage count (most used first)
- Each suggestion shows tag name and count
- Includes nested tags: typing `#proj` shows `#project`, `#project/website`, etc.

#### Completion
- **Tab** or **Enter**: Inserts selected tag
- **Arrow keys**: Navigate suggestions
- **Escape**: Dismiss autocomplete
- Typing filters the list
- Typing `/` after a parent tag filters to children (e.g., `#project/` shows only children of project)

---

## 8. Tab System

### Tab Bar

Located above the editor area, showing all open files as horizontal tabs.

#### Tab Display
- Each tab shows:
  - File icon (based on type)
  - Filename (or "Untitled" for new files)
  - Close button (×) - appears on hover or when tab is active
  - Dirty indicator (dot) for unsaved changes
- Active tab has distinct background (matches editor)
- Inactive tabs have darker background

#### Tab Interactions

| Action | Effect |
|--------|--------|
| Click tab | Switches to that tab |
| Click × button | Closes the tab |
| Middle-click tab | Closes the tab |
| Drag tab | Reorders tabs |
| Double-click empty tab bar area | Creates new file |

#### Tab Keyboard Shortcuts

| Shortcut (macOS) | Shortcut (Win/Linux) | Action |
|------------------|----------------------|--------|
| Cmd+W | Ctrl+W | Close current tab |
| Cmd+Shift+T | Ctrl+Shift+T | Reopen last closed tab |
| Ctrl+Tab | Ctrl+Tab | Switch to next tab |
| Ctrl+Shift+Tab | Ctrl+Shift+Tab | Switch to previous tab |
| Cmd+Shift+] | - | Switch to next tab |
| Cmd+Shift+[ | - | Switch to previous tab |
| Cmd+1-9 | Ctrl+1-9 | Switch to tab by position |

#### Tab Behavior
- Opening a file already in a tab switches to that tab
- Opening a virtual document with same tag reuses existing tab
- Closing the active tab activates the adjacent tab (prefer right, fallback left)
- Closing the last tab shows empty editor state

#### Tab Drag and Drop
- Drag visible with semi-transparent tab preview
- Drop indicator shows between tabs
- Can reorder tabs within the tab bar

### Reopen Closed Tab

- **Cmd+Shift+T / Ctrl+Shift+T**: Reopens the most recently closed tab
- Maintains a stack of recently closed files (up to 10)
- Does not include unsaved files (they're gone)

### Empty Editor State

When no tabs are open:
```
┌─────────────────────────────────────────────────┐
│                                                 │
│              No file is open                    │
│                                                 │
│         Press Cmd+N to create a new file        │
│         Press Cmd+O to open a file              │
│                                                 │
└─────────────────────────────────────────────────┘
```

---

## 9. Image Handling

### Image Viewer

When clicking an image file in the sidebar, the image viewer opens in the main content area.

#### Viewer Layout
```
┌─────────────────────────────────────────────────┐
│ image-name.png              [−] 100% [+]        │
├─────────────────────────────────────────────────┤
│                                                 │
│                                                 │
│              [Image displayed here]             │
│                                                 │
│                                                 │
└─────────────────────────────────────────────────┘
```

#### Controls
- **[−] Zoom Out**: Decreases zoom by 25%
- **[+] Zoom In**: Increases zoom by 25%
- **Percentage display**: Shows current zoom level, click to reset to 100%
- **Zoom range**: 25% to 400%

#### Display
- Image is centered in the viewer
- Scrollbars appear if image exceeds viewport at current zoom

#### Keyboard Shortcuts (when image viewer is focused)
| Shortcut | Action |
|----------|--------|
| Cmd++ / Ctrl++ | Zoom in |
| Cmd+- / Ctrl+- | Zoom out |
| Cmd+0 / Ctrl+0 | Reset to 100% |

### Image Errors

If an image fails to load:
- Warning icon (⚠️) displayed
- Text: "Failed to load image"
- Failed path shown below

---

## 10. Settings & Preferences

### Accessing Settings
- **Cmd+, / Ctrl+,**: Opens settings modal
- **Menu (macOS)**: Opusidian → Preferences
- **Menu (Windows/Linux)**: File → Preferences

### Settings Modal

```
┌─────────────────────────────────────────────────┐
│ Preferences                               [×]   │
├─────────────────────────────────────────────────┤
│                                                 │
│ Font Size                                       │
│ [        16        ] [−] [+]                    │
│                                                 │
│ Font Family                                     │
│ [System Mono                            ▾]      │
│                                                 │
│ Cursor Blink                                    │
│ [✓] Enable cursor blinking                      │
│                                                 │
│ Theme                                           │
│ [One Dark                               ▾]      │
│                                                 │
└─────────────────────────────────────────────────┘
```

### Available Settings

| Setting | Description | Options/Range |
|---------|-------------|---------------|
| Font Size | Editor text size | 12-32 pixels |
| Font Family | Editor font | Dropdown (see below) |
| Cursor Blink | Whether cursor blinks | On/Off |
| Theme | Color theme | One Dark (future: more options) |

### Font Family Options

**System Fonts:**
- System Default
- System Mono

**Sans-Serif:**
- Inter, Helvetica, Arial, Verdana, Segoe UI, Open Sans, Avenir

**Serif:**
- Georgia, Times New Roman, Palatino, Baskerville, Hoefler Text, Iowan Old Style, Cambria, Charter

**Monospace:**
- Fira Code, SF Mono, Menlo, Monaco, Consolas

### Live Preview
- Settings changes apply immediately to the editor
- No restart required

### Persistence
- Settings stored in user's application data directory
- Persist across app restarts
- If settings file is corrupted, falls back to defaults

---

## 11. Visual Design

### Design Philosophy

**This application must look professionally designed.** It should feel polished, intentional, and pleasant to use for extended periods. The aesthetic goal is a modern, minimal dark theme similar to VS Code, Obsidian, or Notion—apps that developers and writers genuinely enjoy using.

**Key principles:**
- **Visual hierarchy**: Important elements stand out; secondary elements recede
- **Consistent spacing**: Padding and margins feel rhythmic and balanced
- **Subtle depth**: Use shadows, borders, and background variations to create layers without being heavy-handed
- **Smooth interactions**: Hover states, transitions, and focus indicators feel responsive but not jarring
- **Breathing room**: Don't cram elements together; whitespace is a feature

**Iteration is expected.** The values below are starting points. During implementation, visually inspect the result (using Playwright screenshots or manual review) and adjust values to achieve the best appearance. If something looks cramped, increase padding. If colors feel harsh, soften them. The goal is a beautiful, usable interface—not mechanical adherence to numbers.

### Color Palette

The color scheme is based on **One Dark**, a popular theme known for comfortable extended use.

#### Background Colors (Reference Values)
| Element | Starting Point | Notes |
|---------|----------------|-------|
| Editor background | `#282c34` | Main content area; should feel spacious |
| Sidebar background | `#21252b` | Slightly darker than editor for contrast |
| Tab bar background | `#21252b` | Matches sidebar |
| Active tab background | Editor color | Creates visual connection to content |
| Modal overlay | ~50% black | Dims background without obscuring it |
| Input background | `#1e2127` | Darker than surroundings; feels "inset" |
| Hover background | Subtle white tint | ~10% opacity; barely visible but present |

#### Text Colors (Reference Values)
| Element | Starting Point | Notes |
|---------|----------------|-------|
| Primary text | `#abb2bf` | Light gray; high readability on dark |
| Secondary/muted | `#5c6370` | For hints, placeholders, less important text |
| Active/selected | `#ffffff` or near-white | Clear emphasis |
| Tags | Purple tone (`#c678dd`) | Distinctive but not harsh |
| Wikilinks | Blue tone (`#61afef`) | Clearly clickable |
| Errors | Warm red (`#e06c75`) | Attention-getting but not alarming |

#### Accent Colors
| Use | Notes |
|-----|-------|
| Primary accent | Blue for buttons, focus rings, active states |
| Success | Green for checkmarks, confirmations |
| Warning/Error | Warm red/orange for errors, destructive actions |

**Color contrast**: All text must be easily readable. Test against WCAG AA guidelines (4.5:1 for normal text). If text feels hard to read, increase contrast.

### Typography

#### Font Choices
**Editor**: Use the system's native monospace font stack for maximum quality:
```
ui-monospace, SFMono-Regular, "SF Mono", Menlo, Monaco, Consolas, monospace
```

**UI elements**: Use the system UI font for native feel:
```
system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif
```

#### Font Sizes (Reference Ranges)
| Element | Range | Notes |
|---------|-------|-------|
| Editor text | 14-18px | Default ~16px; must be comfortable to read |
| UI labels (tabs, sidebar) | 12-14px | Readable but compact |
| Tooltips/hints | 11-13px | Smaller, secondary information |
| Headings in markdown | Scale up from body | H1 noticeably larger; H6 subtle |

**Line height**: Editor text should have generous line height (~1.5-1.7) for readability during extended writing sessions.

### Layout & Spacing

#### Panel Dimensions (Starting Points)
| Element | Reference | Notes |
|---------|-----------|-------|
| Left sidebar | ~200-260px | Wide enough for long filenames |
| Right sidebar | ~180-220px | Narrower; tag names are shorter |
| Tab bar height | ~32-40px | Large enough for comfortable click targets |
| Sidebar item height | ~26-32px | Comfortable but compact list items |

#### Spacing Philosophy
- **Padding inside containers**: Generous (12-20px typically); content shouldn't touch edges
- **Gaps between items**: Consistent rhythm; use multiples of a base unit (e.g., 4px or 8px grid)
- **Tree indentation**: Clear visual hierarchy (~12-20px per level)
- **Editor margins**: Content area should have comfortable padding from all edges

### Component Styling

#### Buttons
**Primary buttons** (like "Open Folder"):
- Solid accent background
- White or light text
- Subtle rounded corners (4-8px radius)
- Comfortable click target (minimum 32px height)
- Slight hover state change (lighter or brighter)

**Icon buttons** (toolbar icons):
- Transparent background; icon only
- Clear hover state (background tint appears)
- Icons should be crisp and centered

#### Inputs
- Slightly darker/inset background
- Subtle border (1px, muted color)
- Clear focus state (accent color border or glow)
- Appropriate padding for comfortable typing

#### Scrollbars
- Styled to match theme (not default browser scrollbars)
- Thin but grabbable (~8-12px)
- Subtle track; more visible thumb
- Smooth fade-in/out or always visible—either works if consistent

### Interactive States

Every interactive element needs clear visual feedback:

| State | Guidance |
|-------|----------|
| **Hover** | Subtle background change; immediate response (<100ms) |
| **Active/Pressed** | Slight darkening or "pressed in" feel |
| **Focus** | Clear outline or ring (for keyboard navigation) |
| **Selected** | Distinct background; maintains text readability |
| **Disabled** | Muted/grayed; clearly non-interactive |
| **Drag** | Element becomes semi-transparent; drop targets highlight |

### Animations & Transitions

**Principle**: Animations should feel snappy and responsive, never sluggish or distracting.

| Effect | Guidance |
|--------|----------|
| Hover transitions | Very fast (50-150ms) |
| Modal open/close | Quick fade (100-200ms) |
| Accordion expand | Fast but smooth (150-250ms) |
| Tab switch | Instant (no animation) |

**Easing**: Use ease-out for elements appearing; ease-in-out for transforms.

**Reduced motion**: Respect system preferences. If user prefers reduced motion, minimize or disable animations.

### Dark Theme Only

The application is dark-mode only (no light theme). This is intentional:
- Reduces eye strain during extended use
- Preferred by the target audience (developers, writers)
- Simpler to perfect one theme than two mediocre ones

### Quality Checklist

Before considering the UI complete, verify:
- [ ] Text is easily readable everywhere
- [ ] Clickable elements have clear hover states
- [ ] Focus indicators are visible for keyboard navigation
- [ ] Spacing feels balanced (not cramped, not wasteful)
- [ ] Color accents are used consistently
- [ ] Scrollbars are styled and functional
- [ ] Modals dim background appropriately
- [ ] Empty states look intentional, not broken
- [ ] Error states are visible but not jarring
- [ ] The overall impression is "this feels nice to use"

---

## 12. Platform Behaviors

### macOS

#### Menu Bar
- Application menu with About, Preferences, Services, Hide/Show, Quit
- Standard system menus follow Apple HIG

#### Keyboard Modifiers
- Cmd for primary shortcuts
- Option for word-level navigation
- Ctrl for some Emacs-style shortcuts

#### Window Controls
- Traffic lights (close, minimize, zoom) in top-left
- Sidebar header area acts as drag region

### Windows / Linux

#### Menu Bar
- No separate application menu
- Preferences moved to File menu
- File menu includes Exit (Alt+F4)

#### Keyboard Modifiers
- Ctrl for primary shortcuts
- Native key behaviors

#### Window Controls
- Standard Windows/Linux window frame
- Close, minimize, maximize in top-right

### Cross-Platform Shortcuts

| Action | macOS | Windows/Linux |
|--------|-------|---------------|
| New | Cmd+N | Ctrl+N |
| Open | Cmd+O | Ctrl+O |
| Save | Cmd+S | Ctrl+S |
| Close Tab | Cmd+W | Ctrl+W |
| Undo | Cmd+Z | Ctrl+Z |
| Redo | Cmd+Shift+Z | Ctrl+Shift+Z / Ctrl+Y |
| Cut | Cmd+X | Ctrl+X |
| Copy | Cmd+C | Ctrl+C |
| Paste | Cmd+V | Ctrl+V |
| Find | Cmd+F | Ctrl+F |
| Replace | Cmd+H | Ctrl+H |
| Find in Workspace | Cmd+Shift+F | Ctrl+Shift+F |
| Quick Open | Cmd+P | Ctrl+P |
| Preferences | Cmd+, | Ctrl+, |

---

## 13. Accessibility

### Keyboard Navigation

- All features are accessible via keyboard
- Tab order follows visual layout (left to right, top to bottom)
- Focus indicators are visible on all interactive elements
- Focus is trapped within modals

### ARIA Support

| Element | ARIA Role |
|---------|-----------|
| Tab bar | `tablist` |
| Individual tabs | `tab` |
| File tree | `tree` |
| File tree items | `treeitem` |
| Modals | `dialog` with `aria-modal="true"` |
| Buttons | `button` |

### Screen Reader Support

- All interactive elements have accessible names
- State changes are announced (e.g., tab switched, file saved)
- Loading states are communicated
- Error messages are announced

### Color Contrast

All text meets WCAG AA contrast requirements:
- Normal text: 4.5:1 minimum
- Large text: 3:1 minimum

### Reduced Motion

- Respects `prefers-reduced-motion` system setting
- When enabled, animations are minimized/disabled

---

## 14. Error Handling

### File Operations

| Error | Handling |
|-------|----------|
| File read failure | Show toast notification with error message |
| File write failure | Show toast notification, mark tab as dirty |
| Invalid path | Show toast notification with validation error |
| File deleted externally | Show toast notification, mark tab as "orphaned" |
| Permission denied | Show toast notification with specific error |

### Image Loading

| Error | Handling |
|-------|----------|
| Image not found | Show placeholder with warning icon and path |
| Invalid image format | Show placeholder with error message |
| Network error (for URLs) | Show placeholder with "Failed to load" |

### Search

| Error | Handling |
|-------|----------|
| Invalid regex | Show inline error message in search input |
| Search timeout | Show "Search timed out" message |

### Settings

| Error | Handling |
|-------|----------|
| Settings file corrupted | Fall back to defaults, log warning |
| Settings write failure | Show toast, continue with in-memory settings |

### Toast Notifications

For transient errors and confirmations:
- Appear in bottom-right corner
- Auto-dismiss after 5 seconds
- Can be manually dismissed
- Stack if multiple toasts
- Types: info, success, warning, error

### Crash Recovery

- On unexpected error, attempt to save all dirty files
- Next launch offers to restore previous session
- Crash reports can be sent (with user permission)

---

## Appendix: Complete Keyboard Shortcut Reference

### Global Shortcuts

| Category | Action | macOS | Windows/Linux |
|----------|--------|-------|---------------|
| File | New File | Cmd+N | Ctrl+N |
| File | New Window | Cmd+Shift+N | Ctrl+Shift+N |
| File | Open File | Cmd+O | Ctrl+O |
| File | Open Folder | Cmd+Shift+O | Ctrl+Shift+O |
| File | Save | Cmd+S | Ctrl+S |
| File | Save As | Cmd+Shift+S | Ctrl+Shift+S |
| File | Close Tab | Cmd+W | Ctrl+W |
| File | Close Window | Cmd+Shift+W | Ctrl+Shift+W |
| File | Preferences | Cmd+, | Ctrl+, |
| Edit | Undo | Cmd+Z | Ctrl+Z |
| Edit | Redo | Cmd+Shift+Z | Ctrl+Shift+Z |
| Edit | Cut | Cmd+X | Ctrl+X |
| Edit | Copy | Cmd+C | Ctrl+C |
| Edit | Paste | Cmd+V | Ctrl+V |
| Edit | Select All | Cmd+A | Ctrl+A |
| Edit | Find | Cmd+F | Ctrl+F |
| Edit | Replace | Cmd+H | Ctrl+H |
| Edit | Find in Workspace | Cmd+Shift+F | Ctrl+Shift+F |
| Navigate | Quick Open | Cmd+P | Ctrl+P |
| Navigate | Go to Line | Ctrl+G | Ctrl+G |
| Navigate | Next Tab | Ctrl+Tab | Ctrl+Tab |
| Navigate | Previous Tab | Ctrl+Shift+Tab | Ctrl+Shift+Tab |
| Navigate | Tab by Number | Cmd+1-9 | Ctrl+1-9 |
| Tab | Reopen Closed Tab | Cmd+Shift+T | Ctrl+Shift+T |

### Editor Shortcuts

| Action | macOS | Windows/Linux |
|--------|-------|---------------|
| Bold | Cmd+B | Ctrl+B |
| Italic | Cmd+I | Ctrl+I |
| Inline Code | Cmd+E | Ctrl+E |
| Strikethrough | Cmd+Shift+S | Ctrl+Shift+S |
| Toggle Checkbox | Cmd+L | Ctrl+L |

### Find Widget Shortcuts

| Action | Shortcut |
|--------|----------|
| Next Match | Enter or ↓ |
| Previous Match | Shift+Enter or ↑ |
| Close | Escape |

---

## Appendix: Menu Structure

### macOS

**Opusidian Menu:**
- About Opusidian
- ─────
- Preferences... (Cmd+,)
- ─────
- Services →
- ─────
- Hide Opusidian (Cmd+H)
- Hide Others (Cmd+Option+H)
- Show All
- ─────
- Quit Opusidian (Cmd+Q)

**File Menu:**
- New File (Cmd+N)
- New Window (Cmd+Shift+N)
- ─────
- Open File... (Cmd+O)
- Open Folder... (Cmd+Shift+O)
- Open Recent →
- ─────
- Save (Cmd+S)
- Save As... (Cmd+Shift+S)
- ─────
- Close Tab (Cmd+W)
- Close Window (Cmd+Shift+W)

**Edit Menu:**
- Undo (Cmd+Z)
- Redo (Cmd+Shift+Z)
- ─────
- Cut (Cmd+X)
- Copy (Cmd+C)
- Paste (Cmd+V)
- Delete
- Select All (Cmd+A)
- ─────
- Find → (submenu)
  - Find... (Cmd+F)
  - Find and Replace... (Cmd+H)
  - Find Next (Cmd+G)
  - Find Previous (Cmd+Shift+G)

**View Menu:**
- Reload (Cmd+R) [debug]
- Toggle Developer Tools (Cmd+Option+I) [debug]
- ─────
- Actual Size (Cmd+0)
- Zoom In (Cmd++)
- Zoom Out (Cmd+-)
- ─────
- Toggle Full Screen (Ctrl+Cmd+F)

**Window Menu:**
- Minimize (Cmd+M)
- Zoom
- ─────
- Next Tab (Ctrl+Tab)
- Previous Tab (Ctrl+Shift+Tab)
- ─────
- Bring All to Front

**Help Menu:**
- Learn More
- Documentation
- Report Issue

### Windows / Linux

**File Menu:**
- New File (Ctrl+N)
- New Window (Ctrl+Shift+N)
- ─────
- Open File... (Ctrl+O)
- Open Folder... (Ctrl+Shift+O)
- Open Recent →
- ─────
- Save (Ctrl+S)
- Save As... (Ctrl+Shift+S)
- ─────
- Preferences (Ctrl+,)
- ─────
- Exit (Alt+F4)

**Edit Menu:**
(same as macOS with Ctrl instead of Cmd)

**View Menu:**
(same as macOS with Ctrl instead of Cmd)

**Window Menu:**
- Next Tab (Ctrl+Tab)
- Previous Tab (Ctrl+Shift+Tab)

**Help Menu:**
(same as macOS)

---

## Future Considerations

Features not yet implemented but planned:
- Light theme option
- Multiple workspaces / workspace switcher
- Outline/document structure view
- Backlinks panel (pages that link to current page)
- Graph view of connections
- Templates for new files
- Export to PDF/HTML
- Sync (optional cloud backup)
- Plugin system
- Custom CSS themes
- Vim keybindings mode
- Split editor (side by side editing)
- Markdown table editor
- Mermaid diagram rendering
- Math/LaTeX rendering
