# Super Grep (`gg`)

An interactive live-search tool powered by `ripgrep` and `fzf`. Type a query and results update in real time with a syntax-highlighted file preview. Press Enter to jump straight into your editor at the matching line.

## Setup

Source the `.ggrc` file in your shell profile:

```bash
source /path/to/supertools/.ggrc
```

This defines the `gg` shell function. Works in both bash and zsh.

### Dependencies

- **ripgrep** (`rg`) — fast recursive search (required)
- **fzf** — fuzzy finder UI (required)
- **bat** — syntax-highlighted preview (optional; falls back to `cat`)
- **pbcopy** / **xclip** / **xsel** — clipboard support (optional)

## Usage

```
gg [OPTIONS] [INITIAL_QUERY]
```

If no query is given, starts with an empty search prompt.

### Command-Line Options

| Option             | Description                                        |
|--------------------|----------------------------------------------------|
| `-a`, `--all`      | Include hidden files (still respects `.gitignore`)  |
| `-u`, `--unrestricted` | Search all files (hidden + ignored)            |
| `-t`, `--theme THEME`  | Set bat preview theme (default: Monokai Extended) |
| `-h`, `--help`     | Show help                                          |

### Examples

```bash
gg                        # start with empty search
gg TODO                   # start searching for "TODO"
gg -a database            # include hidden files
gg -t Dracula password    # use Dracula bat theme
gg -t ansi config         # use terminal colors for preview
```

## Interactive Keyboard Shortcuts

| Key     | Action                                          |
|---------|-------------------------------------------------|
| Type    | Live search — results update as you type        |
| Enter   | Open file at match line in `$EDITOR`            |
| Ctrl-O  | Open file in default application (Finder / xdg) |
| Ctrl-Y  | Copy `file:line` to clipboard                   |
| Ctrl-P  | Toggle preview window                           |
| Ctrl-/  | Cycle preview position (up / down / right / hidden) |
| Esc     | Quit                                            |

## Editor Support

`gg` reads the `$EDITOR` environment variable and adapts the "open at line" command:

| Editor pattern           | Open command          |
|--------------------------|-----------------------|
| `code` / `vscode`       | `code -g file:line`   |
| `subl` / `sublime` / `atom` | `subl file:line`  |
| `vim` / `nvim` / `emacs` / `nano` (default) | `vim +line file` |

## Default Exclusions

The following paths and patterns are excluded from search by default:

- `.git/`, `node_modules/`, `dist/`, `build/`, `target/`
- `.next/`, `.nuxt/`, `.cache/`, `__pycache__/`
- `*.min.js`, `*.map`, `*.pyc`
- `package-lock.json`, `yarn.lock`

Use `-u` / `--unrestricted` to bypass gitignore rules, but the glob exclusions above still apply.

## Preview Themes

When `bat` is installed, the preview pane uses syntax highlighting. Change the theme with `-t`:

| Theme              | Description                      |
|--------------------|----------------------------------|
| Monokai Extended   | High contrast (default)          |
| TwoDark            | GitHub-like, readable            |
| Dracula            | Popular dark theme               |
| OneHalfDark        | Subtle, easy on eyes             |
| ansi               | Uses your terminal colors        |

List all available themes: `bat --list-themes`
