# Text Editor

A simple desktop text editor written in Python with Tkinter.

## Features

- Create new text documents
- Open existing files
- Save and save as text documents
- Undo and redo changes
- Cut, copy, paste, and select all
- Apply bold, italic, and underline formatting to selected text
- Change selected text color
- Exit confirmation dialog
- 800 × 600 adjustable window

## Requirements

- Python 3
- Tkinter (included with most standard Python installations)

On Linux, Tkinter may need to be installed separately. For example, on Debian/Ubuntu:

```bash
sudo apt install python3-tk
```

## Installation

Clone the repository:

```bash
git clone https://github.com/harutokutoda/text-editor.git
cd text-editor
```

## Run

```bash
python3 main.py
```

On Windows, you can usually run:

```bash
python main.py
```

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| New | Ctrl+N |
| Open | Ctrl+O |
| Save | Ctrl+S |
| Undo | Ctrl+Z |
| Redo | Ctrl+Y |
| Cut | Ctrl+X |
| Copy | Ctrl+C |
| Paste | Ctrl+V |
| Select all | Ctrl+A |
| Bold | Ctrl+B |
| Italic | Ctrl+I |
| Underline | Ctrl+U |

## Project Structure

- `main.py` — Creates the main application window and loads each menu module.
- `file_menu.py` — File operations: new, open, save, save as, and exit.
- `edit_menu.py` — Editing operations: undo, redo, clipboard commands, and select all.
- `format_menu.py` — Text formatting and color controls.
- `help_menu.py` — About dialog.

## License

No license has been specified for this project.
