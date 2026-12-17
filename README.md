# dotfiles

Personal macOS development environment, installed by symlinking files from this repo into `$HOME`. It covers the shell (fish), editors (Vim, plus a Neovim setup being trialed), tmux, Hammerspoon automation, git, a set of Homebrew packages, and Claude Code customization (settings, status line, a few personal skills).

There is no build, and most of what is here is config: "testing" a change means sourcing the file or reloading the affected tool (fish, tmux, nvim, Hammerspoon). The few first-party scripts have no test suites; they are checked by running the tool that calls them.

## Requirements

- **macOS.** Config and automation assume a Mac (Homebrew under `/opt/homebrew`, Hammerspoon, iTerm2).
- **Homebrew** is bootstrapped automatically by the `Makefile` if missing.
- After the first install, run `tfenv install latest` once — the `Brewfile` ships `tfenv`, not `terraform`, so there's no `terraform` binary until you do.

## Installation

Clone the repo, then from its root run:

```sh
make          # full setup: files, brews, fish, vim
```

Individual targets:

| Target        | What it does |
|---------------|--------------|
| `make`        | Full setup — runs `files`, `brews`, `fish`, `vim`. |
| `make files`  | (Re)create the `$HOME` symlinks (runs `claude` first to link the Claude subset). Run after adding a new config file. |
| `make brews`  | Install/update Homebrew packages from `Brewfile` (bootstraps Homebrew first), then turn the Cloudflare `cf` CLI's usage telemetry off in its config. |
| `make fish`   | Register fish in `/etc/shells` and set it as the login shell. |
| `make vim`    | Install Vim plugins (via vim-plug) and vim-go's Go binaries. |
| `make claude` | Link only the Claude Code config subset into `~/.claude/` — the portable part, usable on a bare machine (e.g. a dev VM) without the rest of the toolchain. |

Symlinks use `ln -fs` for files and a `LINK_DIR` macro for directories. The macro guards against a footgun: `ln -fns` only replaces an existing symlink, but if the target is already a real directory it silently creates the link *inside* it instead. **When you add a new config file, add a matching `ln` line to the `files` target in the `Makefile`** — otherwise it never reaches `$HOME`.

## What's inside

### Shell

- `config/fish/config.fish` (→ `~/.config/fish/config.fish`) — the login shell: PATH, aliases, functions, prompt. Hooks in direnv, which loads a project's `.envrc` on entering it.
- `config/direnv/direnvrc` (→ `~/.config/direnv/direnvrc`) — helpers available to every `.envrc`. `use gcloud [name]` points `CLOUDSDK_CONFIG` at `~/.config/gcloud-repos/<name>` (default: the `.envrc`'s directory name), and `GOOGLE_APPLICATION_CREDENTIALS` at that directory's `application_default_credentials.json` for Go programs such as Terraform, which ignore `CLOUDSDK_CONFIG`, so each project's gcloud account/project/ADC stays isolated. Keep `.envrc` in the main checkout: a linked worktree under `.claude/worktrees/` has none of its own, so direnv finds the main checkout's in a parent directory.
- `zprofile` (→ `~/.zprofile`) — minimal fallback for macOS's default zsh (puts Homebrew on `PATH`, hooks in direnv, loads nvm); being a login-shell file, it leaves a non-login zsh without direnv. Everything else belongs in the fish config.

### Editors

- `vimrc` + `vim/` (→ `~/.vimrc`, `~/.vim`) — the current Vim setup, using vim-plug. `make vim` installs its plugins. Custom snippets live under `vim/ultisnips/`.
- `config/nvim/` (→ `~/.config/nvim`) — a Neovim setup being trialed (not yet the daily editor), lazy.nvim-based. Plugins are one spec file each under `lua/plugins/`, auto-imported by `lua/config/lazy.lua`; versions pinned in `lazy-lock.json`.

### Terminal multiplexer

- `config/herdr/config.toml` (→ `~/.config/herdr/config.toml`) — herdr, the agent-aware multiplexer replacing tmux. Only `config.toml` is linked, since herdr keeps sockets, logs and session state in the same directory. It lists only non-default settings, carrying over the tmux habits that translate (prefix `ctrl+space`, copy mode on `prefix space`, `"`/`%` splits, `hjkl` focus and `HJKL`/`^H^J^K^L` resize, tmux-style dividers) and adding agent navigation on `prefix [`/`]` and workspaces on `prefix {`/`}`. Workspaces created with `prefix N` open in `~` through a custom command, while tabs and panes keep following the current directory: herdr's `terminal.new_cwd` is a single policy for all three, so it can't express that split on its own. The sidebar's "+ new workspace" goes through that policy rather than the key, so a workspace created there still follows the current directory. `herdr config check` validates it, including keybinding syntax. Because herdr sets `TERM_PROGRAM=herdr`, which hyperlink detection doesn't recognise, the fish config exports `FORCE_HYPERLINK=1` inside herdr panes (`HERDR_ENV` set), so tools such as Claude Code still print clickable links there.
- `tmux.conf` + `tmux/` (→ `~/.tmux.conf`, `~/.tmux`) — plugins are vendored under `tmux/plugins/` (tpm, extrakto, tmux-cowboy); helper scripts in `tmux/scripts/`.
- Inactive panes are dimmed via `window-style`/`window-active-style`, which only recolour cells left on the terminal's default background. Vim takes part in this because `vimrc` sets the jellybeans `background` override to `none`, so it paints no background of its own; anything that legitimately has one (the airline statusline, `CursorLine`, `Visual`) keeps it and does not dim. Changing `window-active-style`'s background therefore changes the background of an active Vim too.

### Hammerspoon

- `hammerspoon/Spoons/` — Lua Spoons (`window-sizer`, `pull-requests`, `minecraft-fkeys`). Only the Spoons are symlinked, not the whole Hammerspoon directory.

### Claude Code

- `claude/` (→ `~/.claude/`) — user config: `CLAUDE.md`, `RTK.md`, `settings.json`, `statusline-command.sh`, `rtk-hook.sh` (linked individually; the last is the `PreToolUse` hook that lets rtk rewrite Bash commands, except a rewrite to `rtk git` in a linked worktree, which worktree isolation would refuse), plus `skills/` (linked as a whole directory) holding a few personal and vendored skills (`/flesh`, `ahrefs`, `humanizer`, `use-spark`). The planning, review, commit and shipping workflow (`/work:next`, `/work:forge`, `/work:polish`, `/work:ship`, …), the task marker and the `code-reviewer` agent come from the `work` plugin of the [`tobiassjosten/claude-plugins`](https://github.com/tobiassjosten/claude-plugins) marketplace, enabled user-wide in `settings.json`. Its work-item commands (`/work:next`, `/work:forge`, `/work:mill`, `/work:add`, …) need a per-project binding set up with `/work:migrate`; the review, commit and shipping commands work without one. The rest of `~/.claude/` (session transcripts, history, caches, installed plugins) is machine state and is never tracked or symlinked. `skills/synced/` and `skills/.trash/` are the mirror image: Claude Code's plugin-sync state and the old copies it moves aside, generated *inside* the repo because `skills/` is symlinked wholesale, and gitignored for that reason.
- `claude/statusline-command.sh` renders two lines: working directory, git state and the work item this tree is bound to, then model, rate-limit usage against elapsed window time, context usage and cost. A session created by `/branch` is marked on the second line with `⑂` and the short id of the conversation it branched from (`claude -r <id>` returns to it), read off the `forkedFrom` stamp Claude Code writes onto every record it copies into the branch; a `/rewind` or a `--resume --fork-session` fork leaves no such stamp and so is not marked. The work-item part is the `work` plugin's `work-status` segment, found through `~/.claude/work-plugin-bin` (written by the plugin's `SessionStart` hook): `◆ <id>` with the title clipped to `TASK_TITLE_MAX` (40) characters, in red when the marker names another branch or no id, and in a main checkout `⇡` with the task trees still holding work. A third line is added whenever the instruction currently driving the session can be identified, so it is always clear what stage of the work Claude is at — slash commands in bold, prose dimmed, read back out of the session transcript. It skips turns that don't drive the work (read-only commands like `/tasks` and `/cost`, session plumbing like `/resume`, asides like `/btw`, and bare nudges like "continue") and keeps walking back to the instruction that does. `/clear` ends the search, since nothing before it still applies; when the search finds nothing the line is omitted. A long instruction is clipped to `PROMPT_MAX` (100) characters with an ellipsis. The search covers the last `PROMPT_SCAN_LINES` (2000) lines of the transcript and rereads the whole file only if that window yields nothing. The tunables — `PROMPT_MAX`, `PROMPT_SCAN_LINES`, `PROMPT_SKIP_COMMANDS` and `PROMPT_SKIP_PROSE` — are all at the top of the script.
- Notifications come from Claude Code itself rather than a hook: `preferredNotifChannel: iterm2_with_bell` rings the pane's bell and raises an iTerm2 banner, and `tmux.conf`'s `monitor-bell` with `bell-action other` highlights whichever window rang. `allow-passthrough on` is there so Claude Code's tab progress indicator — which stays lit while background subagents or workflows are still running, and clears once the session is idle — can reach iTerm2 through tmux.

### Git

- `gitconfig` (→ `~/.gitconfig`) — conditionally includes `gitconfig_stim` (work identity) for repos under `~/projects/stim/`. Uses omnidiff (on trial in place of difftastic, which the `Brewfile` still installs for a revert) as git's external diff, in side-by-side layout, and as the default `git difftool`.
- `gitignore` (→ `~/.gitignore`) — global ignore rules, including direnv's `.envrc` and `.direnv/`.
- `ctags` (→ `~/.ctags`) — universal-ctags configuration.

### Other dotfiles

- `htoprc`, `myclirc` — configs for htop and mycli.
- `dlv/` (→ `~/.dlv`) — Delve (Go debugger) config.
- `default.itermkeymap` — iTerm2 key mappings (import via iTerm2 > Preferences > Profiles (Default) > Keys > Key Mappings).

### Tools

- `Brewfile` — the Homebrew manifest (~50 packages and casks): fish, tmux, vim, ripgrep, bat, tree, gh, jq, go, rust, node, pyenv, tfenv, direnv, database CLIs (mycli, pgcli, mysql-client), `rtk`, and more. Casks: ngrok, tailscale. Installed and updated by `make brews`.
- Cloudflare's `cf` CLI comes from the `cloudflare-cli` formula, which also installs its fish completions. `make brews` turns its usage telemetry off in `cf`'s own config, and `CF_SEND_TELEMETRY=false` is set in `config/fish/config.fish` and in `claude/settings.json`'s `env` (Claude Code's Bash tool does not run fish) as well, since that variable overrides the config. Each project binds its own Cloudflare login with `cf auth activate <profile>` in the main checkout, which also covers its worktrees; the rule for Claude sessions is in `claude/CLAUDE.md` § Live systems.

## Maintenance

Keep this `README.md` in sync with the repo. Whenever a config area, `make` target, or notable tool is added, removed, or restructured, update the relevant section here in the same change so the README never drifts from what the repo actually contains.
