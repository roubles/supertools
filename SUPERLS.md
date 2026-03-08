# Long List (`ll`)

An interactive file browser for the terminal, built on `fzf`. Browse directories, sort and filter files, open them in Vim, or `cd` into directories — all without leaving the tool.

## Setup

Source the `.llrc` file in your shell profile:

```bash
source /path/to/supertools/.llrc
```

This defines the `ll` shell function, the `cdrecent` alias, and the `cdr` shorthand. Works in both bash and zsh.

### Dependencies

- **fzf** — fuzzy finder (core UI)
- **tree** — used in preview pane (falls back to `ls` if unavailable)
- **pbcopy** — clipboard support (macOS; replace for Linux)
- **vim** — default file editor

## Usage

```
ll [OPTIONS] [DIRECTORY]
```

If no directory is given, defaults to the current directory.

### Command-Line Options

Options support substring matching with `--` (e.g., `--tim`, `--time`, `--times` all work).

| Short | Long         | Description                          |
|-------|--------------|--------------------------------------|
| `-t`  | `--time`     | Sort by time, newest first (default) |
| `-s`  | `--size`     | Sort by size, largest first          |
| `-x`  | `--extension`| Sort by file extension               |
| `-r`  | `--reverse`  | Reverse the current sort order       |
| `-d`  | `--directory` | Show directories only               |
| `-f`  | `--files`    | Show files only                      |
| `-l`  | `--paths`    | Show full paths in listing           |
| `-g`  | `--go`       | Go mode: Enter on a dir `cd`s and quits |
| `-h`  | `--help`     | Show help                            |
|       | `--debug`    | Enable debug logging to `/tmp/ll_debug.log` |

## Interactive Keyboard Shortcuts

### Navigation

| Key            | Action                                      |
|----------------|---------------------------------------------|
| Right / Enter  | Enter directory (keep browsing)             |
| Left / Backspace | Go up to parent directory                 |
| Enter (on file)| Open file in Vim                            |
| Esc            | Quit and `cd` to the current browse location |

### Actions

| Key     | Action                                         |
|---------|------------------------------------------------|
| Ctrl-G  | **Go**: `cd` to selected directory and quit    |
| Ctrl-C  | Copy the full path of selected item to clipboard |
| Ctrl-O  | Open in Finder (reveals files, opens folders)  |

### Filter Toggles

| Key     | Filter       |
|---------|--------------|
| Ctrl-A  | Show all     |
| Ctrl-D  | Dirs only    |
| Ctrl-F  | Files only   |

### Sort Toggles

Pressing a sort key while already in that sort mode toggles the reverse order.

| Key     | Sort mode  |
|---------|------------|
| Ctrl-T  | By time    |
| Ctrl-S  | By size    |
| Ctrl-X  | By extension |
| Ctrl-R  | Reverse current sort |

### Display

| Key     | Action               |
|---------|----------------------|
| Ctrl-L  | Toggle full path display |
| Ctrl-P  | Toggle preview pane  |

## Aliases

| Alias      | Expands to             | Description                         |
|------------|------------------------|-------------------------------------|
| `cdrecent` | `ll --directory --go`  | Pick a recent directory and `cd` into it |
| `cdr`      | `cdrecent`             | Shorthand for `cdrecent`            |

## Go Mode (`-g` / `--go`)

When launched with `--go`, pressing Enter on a directory will `cd` into it and exit `ll` immediately, instead of continuing to browse. This turns `ll` into a quick directory picker. The `cdrecent` alias uses this mode with the dirs-only filter.

## How It Works

1. **Listing** — Runs `ls -lhA` with the active sort flags, then pipes through an AWK script that parses permissions, size, date, and filename. Directories get a trailing `/`; symlinks are annotated.
2. **Selection** — The parsed listing is fed to `fzf` with `--expect` to capture which key was pressed. A hidden filename column (field 1, separated by tab) is used for internal logic while the display columns (field 2+) are shown to the user.
3. **Loop** — `ll` runs in a `while true` loop. Each key action either modifies state (sort/filter/directory) and re-renders, or exits the loop. On exit, the shell's working directory is changed to the last browsed location.
4. **Cursor restore** — When navigating up (`..` or Left arrow), the cursor is repositioned on the directory you came from via fzf's `pos()` binding.

## Debugging

```bash
ll --debug
# Then check:
cat /tmp/ll_debug.log
```

The debug log traces argument parsing, fzf invocations, key presses, navigation events, and file operations.
