# BetterIDE

A lightweight Python code editor for Windows and macOS, drawn on the graphics card by its own framework, BetterUI.

**[Download the latest version](https://github.com/JasonOluikpe/BetterIDE-Releases/releases/latest)**

## Downloads

| System | Requirements | File |
|---|---|---|
| Windows | 64-bit Windows 10 or 11 | Ends in `x64.exe` |
| macOS | macOS 27 or newer, Apple silicon (M1 or newer) | Ends in `arm64.dmg` |

[Python](https://www.python.org/downloads/) is needed to run code from BetterIDE. Python 3.14 is recommended. The GitHub features also need [Git](https://git-scm.com/downloads).

## Installation

### Windows

1. Download and open the `.exe` file.
2. If SmartScreen appears, choose **More info**, then **Run anyway**.
3. Follow the installer. Administrator rights are not needed.

### macOS

1. Download and open the `.dmg` file.
2. Drag BetterIDE into the Applications folder.
3. Open BetterIDE. If it is blocked, open **System Settings > Privacy & Security** and choose **Open Anyway**.

These warnings can appear because BetterIDE is not code-signed for Windows or notarized by Apple.

## Features

- **Editor:** several carets, code folding, find and replace, and Python highlighting.
- **Python help:** rest the pointer on a function, method or class to see its inputs, types and description.
- **Mistakes:** errors and wrong types are marked as you write, and a light bulb offers one-click fixes.
- **Imports:** saving adds missing imports that are certain and sorts them.
- **Rename:** change a variable, function, method or class everywhere it is used.
- **Functions:** turn selected lines into a function of their own.
- **Search:** find and replace in one file or the whole project, with match case, whole word and pattern (regex) options. Quick Open finds files by name.
- **Markdown:** a live preview, with editing in place by double-clicking a block.
- **Terminal:** a real built-in terminal, with tab completion and clickable error lines.
- **Run:** the open Python file runs with one shortcut, using a virtual environment.
- **Workspace:** a file tree with drag and drop, undo, and Git change colours.
- **GitHub:** a profile and repository list, with one-click cloning and setup.
- **Sessions:** open files and unsaved work return on the next launch.

## What's New in 2.6

- Pop-ups that describe functions, methods and classes
- Wrong types marked as you write
- One-click fixes, and missing imports added on save
- Rename everywhere, and turning selected lines into a function
- Match case, whole word and pattern search
- Replace across the whole project, with a preview of each change
- Smoother typing and saving in large files
- Fixed: Open File showed "Something went wrong" instead of the file window

## Shortcuts

### Files and tabs

| Action | Windows | macOS |
|---|---|---|
| New tab | `Ctrl+N` | `Cmd+N` |
| Open a file | `Ctrl+O` | `Cmd+O` |
| Open a folder | `Ctrl+K` | `Cmd+K` |
| Quick Open | `Ctrl+P` | `Cmd+P` |
| Save | `Ctrl+S` | `Cmd+S` |
| Save as | `Ctrl+Shift+S` | `Cmd+Shift+S` |
| Close tab | `Ctrl+W` | `Cmd+W` |
| Reopen closed tab | `Ctrl+Shift+T` | `Cmd+Shift+T` |
| Close the project | `Ctrl+Shift+W` | `Cmd+Shift+W` |
| Go to the first or second tab | `Ctrl+1` / `Ctrl+2` | `Cmd+1` / `Cmd+2` |
| Swap the left and right tabs | `Ctrl+3` | `Cmd+3` |

### Python

| Action | Windows | macOS |
|---|---|---|
| Run the current file | `Ctrl+Enter` | `Cmd+Enter` |
| Show fixes and suggestions | `Ctrl+.` | `Cmd+.` |
| Rename everywhere | `F2` on a name | `Fn+F2` on a name |
| Go to a definition or list its uses | `Ctrl+Click` on a name | `Cmd+Click` on a name |

If the function keys are set as standard function keys in the macOS keyboard settings, `F2` works without `Fn`.

### Editing

| Action | Windows | macOS |
|---|---|---|
| Toggle comment | `Ctrl+/` | `Cmd+/` |
| Duplicate line | `Ctrl+D` | `Cmd+D` |
| Cut line, with nothing selected | `Ctrl+X` | `Cmd+X` |
| Move line up or down | `Alt+Up` / `Alt+Down` | `Option+Up` / `Option+Down` |
| Add a caret | `Alt+Click` | `Option+Click` |
| Larger or smaller text | `Ctrl+Plus` / `Ctrl+Minus` | `Cmd+Plus` / `Cmd+Minus` |

### Search

| Action | Windows | macOS |
|---|---|---|
| Find | `Ctrl+F` | `Cmd+F` |
| Find and replace | `Ctrl+R` | `Cmd+R` |
| Search the project | `Ctrl+Shift+F` | `Cmd+Shift+F` |
| Replace in the project | `Ctrl+Shift+R` | `Cmd+Shift+R` |
| Match case | `Alt+C` | `Cmd+Option+C` |
| Whole word | `Alt+W` | `Cmd+Option+W` |
| Pattern (regex) | `Alt+R` | `Cmd+Option+R` |

### Panels

| Action | Windows | macOS |
|---|---|---|
| Show or hide the terminal | `Ctrl+T` | `Cmd+T` |
| Show or hide the workspace | `Ctrl+E` | `Cmd+E` |
| Show or hide hidden files | `Ctrl+Shift+.` | `Cmd+Shift+.` |

## Updates

BetterIDE checks this repository for new versions when it starts. Nothing is downloaded until **Install & Restart** is chosen.

## Uninstalling

- **Windows:** open **Settings > Apps > Installed apps** and uninstall BetterIDE. Files saved inside its installation folder are deleted too.
- **macOS:** move BetterIDE from Applications to the Trash.

## License

Copyright (c) 2026 Jason Oluikpe. All rights reserved.

BetterIDE is proprietary software and may be used for personal or commercial work. It may not be modified, resold or redistributed. See [LICENSE.txt](LICENSE.txt) for the full terms. Third-party notices are included in the app, under **View licenses** on the welcome screen.
