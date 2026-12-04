# Configuring Nash with config.nash

## File and loading order

The main file is **`~/.config/nash/config.nash`**. When `XDG_CONFIG_HOME` is set, it is
`$XDG_CONFIG_HOME/nash/config.nash`. It contains ordinary Nash commands and comments beginning
with `#`, like a shell startup file. Nash loads it for interactive sessions only.

Startup applies built-in defaults, executes `config.nash`, sources an additional
`startup.file` if explicitly configured, then loads command history. If `config.nash` exists,
legacy `config.toml` is ignored completely. If it is absent, older TOML configs still work.
Nash does not rename, overwrite or automatically convert your old config. Starship's own TOML
configuration remains Starship's format.

`nash --no-config` skips personal config and startup files. Running `nash -c '...'` or a script
also skips automatic personal configuration. You can still explicitly `source` a file.

## Change and inspect settings

```sh
config set prompt.engine native
config get prompt.engine
config set autosuggestions.enabled false
config get autosuggestions.enabled
```

Changes apply to the running shell. To retain them for new terminals, put the commands in
`config.nash`. Nash does not automatically rewrite your config after interactive changes.
Run `config --help` for the command interface. Unknown settings, invalid booleans, invalid
ranges and unsupported actions report an error and leave the previous setting intact.

| Key | Accepted values | Default / effect |
|---|---|---|
| `prompt.engine` | `native`, `starship` | `native` |
| `prompt.theme` | installed theme name or theme file path | built-in Nash prompt initially |
| `prompt.left` | quoted template string | Nash label, directory, branch and status-aware arrow |
| `prompt.right` | quoted template string | empty |
| `prompt.timeout_ms` | integer 50–10000 | 1500; Starship helper deadline |
| `colors.enabled` | `true`/`false`, `on`/`off` | true; native prompt/editor colors |
| `autosuggestions.enabled` | boolean | true |
| `highlighting.enabled` | boolean | true |
| `completion.enabled` | boolean | true |
| `history.enabled` | boolean | true |
| `history.path` | quoted path; `~` supported | `$XDG_DATA_HOME/nash/history` or `~/.local/share/nash/history` |
| `history.limit` | integer 1–1000000 | 5000; in-memory limit, not disk rotation |
| `integrations.fastfetch.enabled` | boolean | false; run Fastfetch once on interactive startup if installed |
| `integrations.eza.enabled` | boolean | false; manage `ll`, `la`, `lt` shortcuts if Eza exists |
| `integrations.bat.enabled` | boolean | false; manage `view` using Bat or batcat if found |
| `editor.autocd` | boolean | false; enter a directory by typing its name |
| `startup.file` | quoted path | empty; optional additional Nash script |

## Native prompt and themes

### Try a theme

Run these commands inside Nash. `theme` prints the active selection on the first line and
the bundled names on the second. Switching themes takes effect at the next prompt.

```sh
config set prompt.engine native
theme miku
theme
```

From an uninstalled checkout, run `theme ./themes/miku.toml` inside Nash from the
repository root. Use explicit paths for any bundled file in the catalog below.

### Keep your selection

Add these lines to `~/.config/nash/config.nash` and open a new Nash session.
If you set `XDG_CONFIG_HOME`, use `$XDG_CONFIG_HOME/nash/config.nash`.

```sh
config set prompt.engine native
config set prompt.theme miku
```

`config get prompt.theme` shows the current selection. For a custom file outside the theme
directory, use a quoted absolute path so startup can find it from any working directory.

### Bundled themes

Run `theme NAME` with any name below. The filename column shows the file Nash picks
for an installed name when no personal override exists.

| Name | File | Prompt layout |
|---|---|---|
| `miku` | `miku.toml` | Teal directory and pink Git branch on the first line, teal input marker on the second. Failed status on the right. |
| `catppuccin` | `catppuccin.toml` | Mocha lavender directory and teal Git branch. Failed status on the right. |
| `tokyo-night` | `tokyo-night.toml` | Blue directory and violet Git branch. Clock and failed status on the right. |
| `monochrome` | `monochrome.toml` | Terminal foreground, bold directory, dim Git branch, and a plain status marker. |
| `everforest` | `everforest.toml` | Soft green directory and muted gold Git branch. Failed status on the right. |
| `kanagawa` | `kanagawa.toml` | Wave blue directory and gold Git branch. POSIX mode indicator and clock on the right. |
| `solarized` | `solarized.toml` | Blue directory and cyan Git branch. POSIX mode indicator and failed status on the right. |
| `classic` | `classic.conf` | Green directory and status arrow. Failed status on the right. |
| `default` | `default.conf` | User, host, blue directory, and Git branch. POSIX mode indicator and clock on the right. |
| `dracula` | `dracula.conf` | Lavender directory and status arrow. Failed status on the right. |
| `gruvbox` | `gruvbox.conf` | Olive directory and status arrow. Failed status on the right. |
| `minimal` | `minimal.conf` | Gray directory and status arrow. Failed status on the right. |
| `modern` | `modern.conf` | Cyan directory and status arrow. Failed status on the right. |
| `mono` | `mono.conf` | Plain user, host, directory, and status marker. |
| `nebula` | `nebula.conf` | Two-line blue frame with Nash label, directory, Git branch, and failure indicator. Clock on the right. |
| `nord` | `nord.conf` | Frost blue directory and status arrow. Failed status on the right. |
| `power` | `power.conf` | Colored user and host block with a Powerline separator, directory basename, and Git branch. POSIX mode indicator and clock on the right. |
| `rice` | `rice.conf` | Star marker, colorful user and host, directory, and Git branch. POSIX mode indicator, clock, and status icon on the right. |
| `rose-pine` | `rose-pine.conf` | Dusty pink directory and status arrow. Failed status on the right. |

The stock startup prompt is built into Nash. The `default` name also selects a
bundled template when explicitly loaded with `theme default`.

### Write a custom TOML theme

Create `~/.config/nash/themes/my-theme.toml` (or use your XDG config directory).
Both top-level keys must be strings. Use an empty right template to hide it.
Keep a trailing space on the left template to separate the prompt from your input.

```toml
prompt_left = "{bold}{#39c5bb}{cwd}{reset}{#ff77aa}{branch}{reset}\n{arrow} "
prompt_right = "{dim}{time}{reset} {fail}"
```

Run `theme my-theme` to preview it. Run the command again after edits to reload
both templates. TOML double-quoted strings use `\n` for a line break and
`\\` for a literal backslash. Legacy `.conf` templates support those same two
escapes and can still be loaded by path, including the older Catppuccin, Tokyo
Night, and Monochrome variants.

Named lookup checks these locations in order, trying `.toml` before `.conf`
for each entry:

1. The named file under `~/.config/nash/themes/` or its XDG equivalent.
2. The generic personal file `~/.config/nash/theme.toml` or `theme.conf`, with the same XDG rule.
3. The configured installation's theme directory, then `/usr/local/share/nash/themes/`
   and `/usr/share/nash/themes/`.

Names containing a slash or ending in `.toml` or `.conf` are read as paths.
Use `./` for a local path and an absolute path for a template you load at startup.

For quick overrides in `config.nash`, set the theme first and then set either
template. A later theme command replaces both templates for TOML themes.

```sh
config set prompt.theme miku
config set prompt.right '{dim}{time}{reset}'
```

### Prompt template reference

| Token | Expands to |
|---|---|
| `{cwd}`, `{base}` | Current directory with home shortened to `~`, or just the directory name. |
| `{user}`, `{host}` | User name and short hostname. |
| `{branch}`, `{git}` | Git branch or abbreviated detached commit, with a leading branch marker or in parentheses. Both are empty when Nash finds no Git information. |
| `{status}`, `{jobs}` | Last exit status and the number of active background jobs. |
| `{char}`, `{arrow}` | Plain `$` or `!`, or an arrow colored green on success and red on failure. |
| `{ok}`, `{fail}` | Success/failure icon, or a failure-only icon and exit code. |
| `{mode}`, `{time}` | POSIX mode indicator when enabled, and local time in 24-hour `HH:MM` format. |

| Style | Tokens |
|---|---|
| ANSI foreground | `{black}`, `{red}`, `{green}`, `{yellow}`, `{blue}`, `{magenta}`, `{cyan}`, `{white}` |
| Bright foreground | `{br_red}`, `{br_green}`, `{br_yellow}`, `{br_blue}`, `{br_magenta}`, `{br_cyan}`, `{br_white}` |
| 256-color foreground | `{orange}`, `{purple}`, `{pink}`, `{gray}`, `{teal}`, `{lime}` |
| True-color foreground | `{#RRGGBB}`, for example `{#39c5bb}` |
| ANSI background | `{on_black}`, `{on_red}`, `{on_green}`, `{on_yellow}`, `{on_blue}`, `{on_magenta}`, `{on_cyan}`, `{on_white}` |
| Text style | `{bold}`, `{dim}`, `{reset}` |

A right prompt appears only when it fits on the input row alongside typed text and
suggestions. Native prompt colors honor `colors.enabled`, `NO_COLOR`, and `TERM=dumb`.
Unicode symbols and ANSI palette colors depend on your terminal font and settings.
See [theme troubleshooting](TROUBLESHOOTING.md#starship-or-a-theme-is-missing) for common issues.

## Switch to Starship later

```sh
config set prompt.engine starship
```

Starship reads its own config: normally `~/.config/starship.toml`, or the path in
`STARSHIP_CONFIG`. For example:

```sh
export STARSHIP_CONFIG="$HOME/.config/starship/fish.toml"
config set prompt.engine starship
```

You do not need to run `starship init bash` or source Fish initialization code. Nash passes
status, directory, duration, width, pipeline statuses and jobs directly. To switch back,
set `prompt.engine native`. Use `nash-prompt --engine native` or `--engine starship` to preview
without changing the active engine. The preview builtin prints rendered prompt text.

## Native tool settings

```sh
config set integrations.fastfetch.enabled true
config set integrations.eza.enabled true
config set integrations.bat.enabled true
```

Every setting is opt-in. Missing programs are skipped. Eza adds `ll`, `la`, and `lt`; Bat
adds `view` with paging disabled and checks `batcat` when `bat` is absent. Existing aliases
are preserved. Define native settings before your own overriding aliases if desired.
Disabling a tool removes only unchanged shortcuts managed by Nash, leaving custom aliases intact.
`integrations` shows availability and whether each native adapter is enabled.

Fastfetch runs once after interactive startup configuration. Changing the flag or sourcing a
config does not immediately run the banner; restart Nash or run `fastfetch` manually. Do not
also add a separate Fastfetch startup command unless you intend two banners. Prompt/command
exit status is preserved across the native startup adapter. See [tool recipes](TOOLS.md).

## Hooks, keys and extra files

```sh
# Clear first so reloading does not register the same hook twice.
config unhook chpwd
has zoxide && config hook chpwd 'zoxide add "$PWD"'
config bind Ctrl-F accept-suggestion
config bind Ctrl-R history-search
source ~/.config/nash/aliases.nash
```

The last line requires that file to exist; omit it until you create it. `config hook POINT
'COMMAND'` appends a Nash command. Points are `preexec` (before interactive commands),
`precmd` (before prompts) and `chpwd` (after successful cd). Hooks run synchronously, preserve
the preceding command's status and suppress hook recursion. Use single quotes around deferred
variables so they expand when the hook runs. `config unhook POINT` clears a point.

Bindings support `Ctrl-A`, `Ctrl-E`, `Ctrl-F`, `Ctrl-R`, `Right`, or a literal terminal sequence.
Actions: `accept-suggestion`, `history-search`, `beginning-of-line`, `end-of-line`.
`config unbind KEY` removes a custom override and restores built-in handling for that key.
See [keybindings](KEYBINDINGS.md).

## Compatibility and troubleshooting

A `config.nash` file can use supported assignments, aliases, commands, pipes, source and
`&&`/`||`. It cannot use Fish `set -g`, `$argv`, `end`, Bash functions or `if`/`for` yet.
See [troubleshooting](TROUBLESHOOTING.md) if `config` is reported as an unknown command: your
installed executable may predate this feature and needs rebuilding/reinstallation.
