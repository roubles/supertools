# Long List (`ll`) — Developer Notes

Technical considerations and lessons learned for maintaining and extending `ll`.

## Shell Compatibility (bash + zsh)

### No word-splitting on unquoted variables in zsh

Zsh does **not** word-split unquoted variables by default (`SH_WORD_SPLIT` is off). Any variable that holds multiple arguments must be an **array**, not a space-separated string.

```bash
# WRONG — works in bash, breaks in zsh (treated as single string)
ls_cmd="command ls -lhA -t"
$ls_cmd

# CORRECT — works in both
ls_cmd=(command ls -lhA -t)
"${ls_cmd[@]}"
```

This applies to `ls_cmd` and `pos_bind` in the codebase. If adding new multi-word command variables, always use arrays.

### No `export -f` in zsh

Bash can export functions to child processes with `export -f`. Zsh has no equivalent. Since fzf runs bindings (like `execute-silent`) in subprocesses, exported functions are unavailable there.

**Solution:** Write helper logic to a standalone script file (e.g., `/tmp/_ll_copy_to_clipboard.sh`) at source time, then call the script from fzf bindings.

### Parameter expansion differences

```bash
# WRONG — leaves ghost empty args in the list
set -- "${@/--debug/}"

# CORRECT — filter into a new array
new_args=()
for arg in "$@"; do
    [[ "$arg" == "--debug" ]] || new_args+=("$arg")
done
set -- "${new_args[@]}"
```

The substitution approach replaces the match with `""` but keeps the empty positional parameter. In the argument-parsing loop, this empty arg falls through to the `*)` catch-all and corrupts `dir`.

## macOS / BSD Considerations

### `ls` flags

macOS ships BSD `ls`, not GNU coreutils. Key differences:

- `--color=always` is GNU-only. BSD uses `-G`. The preview pane uses `--color=always` with `2>/dev/null` as a fallback — if `tree` is installed, this path is skipped entirely.
- Sort flags (`-t`, `-S`, `-X`) work the same on both.

### `awk` (BSD vs gawk)

macOS ships BSD `awk` (version 20200816). It supports standard POSIX awk including `!=`, `&&`, nested `if`, etc. No gawk-specific features are used.

Note: the `!=` operator was observed to fail when passed through certain shell evaluation layers (e.g., Claude Code's Bash tool), but works correctly when sourced normally in both bash and zsh. This is not a real runtime issue.

### Clipboard

`pbcopy` is macOS-only. For Linux support, the copy helper script (`/tmp/_ll_copy_to_clipboard.sh`) would need to detect the platform and use `xclip -selection clipboard` or `xsel --clipboard` instead.

## Architecture

### The fzf loop pattern

`ll` uses a `while true` loop that re-invokes `fzf` on each iteration. This is intentional — it allows the shell to update state (sort order, filter mode, current directory) between iterations and rebuild the listing. fzf's built-in `reload` action could replace this but would make state management (sort/filter toggles, directory tracking) significantly more complex.

### Hidden field for filenames

The listing uses a tab-delimited format where field 1 is the raw filename (used internally) and fields 2+ are the display columns. fzf is configured with `--delimiter='\t' --with-nth=2..` to hide the filename field from the user while still making it available via `{1}` in bindings and expect output.

### Cursor restore

When navigating up (Left arrow or selecting `..`), the previous directory name is saved in `restore_name`. On the next loop iteration, the listing is searched for that name and fzf is given `--bind load:pos(N)` to position the cursor there. This makes navigating back up feel natural.

### Environment variables for fzf subprocesses

`LL_DIR` and `DEBUG_MODE` are exported so that fzf's `--preview` command (which runs in a subprocess) can access the current directory and debug state. These are the only values the preview needs — everything else is passed via fzf flags.

## Adding New Features

### New keyboard shortcut

1. Add the key to the `--expect=` list in the fzf invocation
2. Add a handler block after the `# --- SHORTCUTS ---` comment
3. Use `continue` to re-render the listing, or `break` to exit
4. Update the help text in `show_usage()` and the `help_line` status bar
5. Document in SUPERLS.md

### New sort mode

1. Add a CLI flag in the `case` statement
2. Add a `ctrl-*` toggle in the shortcuts section (follow the existing pattern: if already in that mode, toggle reverse; otherwise switch to it)
3. Set the appropriate `ls` sort flag in `sort_flag`
4. Add a display name in the dynamic header section

### New filter mode

1. Add the mode string to `filter_mode` (currently: `all`, `files`, `dirs`)
2. Update the AWK script to handle the new filter
3. Add a `ctrl-*` toggle shortcut
4. Update the header display logic

## Debugging

Run `ll --debug` and inspect `/tmp/ll_debug.log`. The log covers:

- `[INIT]` — argument parsing, final settings
- `[PARSE]` — each argument as it's processed
- `[LOOP]` — each iteration of the main loop
- `[FZF]` — fzf invocation details and raw output
- `[KEY]` — which key was captured
- `[POS]` — cursor restore attempts
- `[SHORTCUT]` — shortcut key handling
- `[NAV]` — directory navigation
- `[ACTION]` — file/directory actions
- `[EXIT]` — final state on exit

## File Layout

```
.llrc            — Shell function and aliases (source in profile)
SUPERLS.md       — User documentation
SUPERLS_DEV.md   — This file (developer notes)
```
