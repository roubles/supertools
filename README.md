# supertools

A collection of shell utilities for macOS. Works in both bash and zsh.

## Tools

### Super ls (`ll`)

An interactive file browser built on `fzf`. Browse directories with sorting, filtering, preview, and keyboard-driven navigation.

```bash
source /path/to/supertools/.llrc
ll              # browse current directory
ll ~/projects   # browse a specific directory
cdr             # pick a recent directory and cd into it
```

- [User Guide](SUPERLS.md) — setup, options, keyboard shortcuts, aliases
- [Developer Notes](SUPERLS_DEV.md) — architecture, shell compatibility, extending the tool

### Super Grep (`gg`)

Interactive live-search powered by `ripgrep` and `fzf`. Results update as you type, with syntax-highlighted preview and one-key editor jump.

```bash
source /path/to/supertools/.ggrc
gg              # start with empty search
gg TODO         # start searching for "TODO"
gg -a database  # include hidden files
```

- [User Guide](SUPERGREP.md) — setup, options, keyboard shortcuts, themes
# supertools
