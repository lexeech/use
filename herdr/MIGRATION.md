# tmux → herdr migration guide

Move a tmux-based workflow to [herdr](https://github.com/herdrdev/herdr) on a fresh laptop.
Covers every piece of the setup: install, config, shell switcher, terminal + editor
integration, and rebuilding sessions from an existing tmux layout.

Replace every `<...>` placeholder with your own names/paths. No project names are baked in.

---

## 0. Concepts (how herdr maps to tmux)

| tmux            | herdr                         |
|-----------------|-------------------------------|
| server          | **session** (named, own server process + socket) |
| session         | **workspace** (a "space")     |
| window          | **tab** inside a workspace    |
| pane            | pane                          |

- Each **named session** is its own server process with its own socket at
  `~/.config/herdr/sessions/<name>/herdr.sock`. The unnamed `default` session lives at
  `~/.config/herdr/herdr.sock`.
- Layout (workspaces, tabs, cwds) is persisted to disk per session — it survives reboot.
  **Running processes do not survive**: stopping a server or rebooting kills live shells/agents;
  only the layout comes back.
- A client is bound to one server. There is **no in-place session swap** and **no programmatic
  detach** — detach is a keybind only. Switching sessions = detach, then attach another.

---

## 1. Prerequisites

```sh
# herdr itself — install per upstream instructions:
#   https://github.com/herdrdev/herdr
# verify:
herdr --version

# fzf powers the session picker (the `hs` function below):
brew install fzf
```

`herdr` must be on `PATH`. Confirm `which herdr` resolves before continuing.

Useful discovery commands:

```sh
herdr --help
herdr --default-config          # prints a full default config.toml to crib from
herdr api schema                # API surface
herdr session list              # list named sessions
```

---

## 2. Main config — `~/.config/herdr/config.toml`

Drop this in verbatim. Comments explain each non-default choice so you can tweak later.

```toml
onboarding = false

[theme]
name = "gruvbox"
auto_switch = false

[theme.custom]
# sidebar/panel divider (both bars; vertical renders a touch lighter due to glyph coverage)
surface_dim = "#7d7d7d"

[ui.toast]
delivery = "herdr"

[ui.sound]
enabled = true

[ui]
status_indicators = "symbols"
agent_panel_sort = "priority"
hide_tab_bar_when_single_tab = true

[keys]
prefix = "backtick"

# session / global
help = "prefix+?"
settings = ""
detach = "prefix+s"
reload_config = ""
open_notification_target = "prefix+o"
toggle_sidebar = "prefix+b"

# workspace / space
workspace_picker = "prefix+w"
goto = ""
new_workspace = "prefix+c"
rename_workspace = "prefix+comma"
close_workspace = "prefix+x"
previous_workspace = ""
next_workspace = ""
switch_workspace = "prefix+1..9"

# worktree
new_worktree = ""
open_worktree = ""
remove_worktree = ""

# agent
previous_agent = ""
next_agent = ""
focus_agent = ""

# tab
new_tab = "prefix+shift+c"
rename_tab = "prefix+shift+comma"
previous_tab = "prefix+left"
next_tab = "prefix+right"
move_tab_previous = ""
move_tab_next = ""
switch_tab = "prefix+shift+1..9"
close_tab = "prefix+shift+x"

# pane: focus / cycle
focus_pane_left = ""
focus_pane_down = ""
focus_pane_up = ""
focus_pane_right = ""
cycle_pane_next = ""
cycle_pane_previous = ""
last_pane = ""

# pane: split / manage
split_vertical = ""
split_horizontal = ""
close_pane = ""
zoom = ""
rename_pane = ""
edit_scrollback = ""
clear_pane = ""

# pane: resize
resize_mode = ""
resize_pane_left = ""
resize_pane_down = ""
resize_pane_up = ""
resize_pane_right = ""

# remote only
remote_image_paste = "ctrl+v"

# navigate-mode
navigate_workspace_up = "up"
navigate_workspace_down = "down"
navigate_pane_left = ""
navigate_pane_down = ""
navigate_pane_up = ""
navigate_pane_right = ""

[ui.sidebar.agents]
# agent-name row removed
rows = [["state_icon", "machine", "workspace", "tab"]]

[ui.sidebar.spaces]
# branch and git_status removed; show only the workspace name row
rows = [["state_icon", "workspace"]]
```

### Config notes / gotchas

- **Prefix is the backtick `` ` ``.** To type a literal backtick, press it twice.
  Punctuation keys are named tokens in this file: `backtick`, `comma`, `minus`.
- **`detach = "prefix+s"`** detaches only — it does **not** stop the server. (Stopping a
  server is `herdr --session <name> server stop`; don't run that on a session you want alive.)
- An empty string (`key = ""`) **unbinds** that action. Two actions on the same chord
  collide — the server keeps one and disables the other, so keep chords unique.
- Colors accept hex (`#rrggbb`), `rgb(r,g,b)` (channels 0–255), or named colors.
  `surface_dim` colors both the sidebar/panel dividers; the vertical bar looks slightly
  lighter than the horizontal one due to glyph coverage, not color — not fixable in config.
- `hide_tab_bar_when_single_tab` hides the tab row when a workspace has one tab.
- `agent_panel_sort = "priority"` sorts the agent panel by priority. The sort-mode label
  shown in the panel is hardcoded in herdr and can't be hidden via config.
- Sidebar `rows` arrays control what each row shows. Removing a token (e.g. `branch`,
  `git_status`, agent name) drops it from the label.

### Applying config changes safely

```sh
herdr server reload-config         # applies to the running default server
```

**Never reload/stop a live session you're using just to test config.** Validate on a
throwaway instead:

```sh
herdr --session cfgcheck server            # start headless throwaway
herdr --session cfgcheck server reload-config   # expect: {"diagnostics":[],"status":"applied"}
herdr --session cfgcheck server stop
herdr session delete cfgcheck
```

---

## 3. Shell switcher — `hs` in `~/.zshrc`

A zsh **function** (not an alias — aliases can't take args). Attaches to a session by name,
or opens an fzf picker. After you detach, the picker reappears in the same window.

```zsh
# herdr session switcher, same terminal window.
# hs [name]   -> attach; after you detach (`+s) the picker reappears,
#                pick another to re-attach in THIS window. Esc/Ctrl-C to quit.
hs() {
  local s="${1:-}"
  while :; do
    if [ -z "$s" ]; then
      s=$(herdr session list | awk 'NR>1 && $1!="default"{print $1}' \
            | fzf --prompt='herdr> ' --height=40% --reverse) || break
      [ -n "$s" ] || break
    fi
    herdr session attach "$s"   # blocks until you detach
    s=""                        # back to picker after detach
  done
}
```

Notes:
- `NR>1` skips the `herdr session list` header; `$1!="default"` hides the default session.
- The detach keybind must match your config (`prefix+s` above; prefix = backtick).
- To impose a **custom order** on the picker, pipe the names through an `awk` priority map
  before fzf. Example scaffold (fill in your own preferred names):

  ```zsh
  # ... | awk 'BEGIN{n=split("<name1> <name2> <name3>",p);for(i=1;i<=n;i++)k[p[i]]=i}
  #            {r=k[$1]; if(r=="")r=99; printf "%02d\t%s\n",r,$1}' \
  #     | sort -k1,1n -s | cut -f2- | fzf ...
  ```

Reload after editing: `source ~/.zshrc`.

---

## 4. Ghostty — `~/.config/ghostty/config`

Launch the picker on startup (replaces the old tmux autostart):

```
confirm-close-surface = false

# launch the herdr session picker on startup (replaces old tmux startup script)
command = zsh -ic hs
```

`zsh -ic hs` runs an **interactive** shell (so `~/.zshrc` and the `hs` function load),
then runs `hs`. When you quit the picker (Esc/Ctrl-C) the surface closes.

---

## 5. Zed / Zed Preview — `~/.config/zed/tasks.json`

Zed stable and Preview share this file (no separate preview config). A task runs `hs`
inside Zed's terminal:

```json
[
  {
    "label": "✨",
    "command": "hs",
    "hide": "on_success",
    "use_new_terminal": false,
    "allow_concurrent_runs": false
  }
]
```

Add any other tasks you use alongside it. Bind/run the task via Zed's task runner.

---

## 6. Recreate sessions from an existing tmux layout

Goal: **each tmux session → a herdr session; each tmux window → a workspace with one tab,
that tab's shell `cd`'d to the window's directory, running no script.**

### 6a. Capture the tmux layout (on the old machine or from a running tmux)

```sh
# session | window | window dir
tmux list-windows -a -F '#{session_name}	#{window_name}	#{pane_current_path}'
```

Save that output; it's your source map. (If tmux isn't running, reconstruct from memory
or from `~/.tmux.conf` / a resurrect file.)

### 6b. Build sessions headless

A named session can be driven without a TTY:

```sh
herdr --session <name> server            # start headless server for <name>
herdr --session <name> <api-command>     # drive it (create workspaces, etc.)
herdr --session <name> server stop       # stop when done building
```

Check the exact workspace/tab-creation verbs for your herdr version with
`herdr --session <name> --help` and `herdr api schema`. The pattern per window:

1. create a workspace named after the window,
2. create/ensure one tab in it,
3. set that tab's cwd to the window dir (or send `cd <dir>` + Enter) — **run nothing else**.

### 6c. Scripted builder (template)

Keep a builder script in `~/.config/herdr/` so it's reproducible. Fill `MAP` from 6a:

```sh
#!/usr/bin/env bash
set -euo pipefail

# "session|workspace|cwd" per line — one line per tmux window
MAP='
<session-a>|<workspace-1>|<~/path/one>
<session-a>|<workspace-2>|<~/path/two>
<session-b>|<workspace-1>|<~/path/three>
'

# group by session, start each server, create workspaces, stop server
printf '%s\n' "$MAP" | awk -F'|' 'NF==3{print $1}' | sort -u | while read -r SESSION; do
  herdr --session "$SESSION" server
  printf '%s\n' "$MAP" | awk -F'|' -v s="$SESSION" 'NF==3 && $1==s' | while IFS='|' read -r _ WS CWD; do
    # TODO: replace with your herdr version's real workspace/tab/cwd verbs:
    #   herdr --session "$SESSION" workspace create "$WS"
    #   herdr --session "$SESSION" tab set-cwd "$WS" "${CWD/#\~/$HOME}"
    echo "build: session=$SESSION workspace=$WS cwd=${CWD/#\~/$HOME}"
  done
  herdr --session "$SESSION" server stop
done
```

Run it once on the new laptop; then attach with `hs`.

---

## 7. Persistence across reboot

- Layout persists automatically (`session.json` + `session-snapshots/` under each session dir).
  After reboot, `herdr session attach <name>` brings the layout back.
- **Processes don't persist.** Shells come back at their cwd but empty; agents aren't resumed.
- herdr does not auto-launch servers at login by itself. If you want sessions warm at boot,
  add a launch step (your own launchd agent, or just attach on demand via `hs`).

---

## 8. Quick checklist for the new laptop

- [ ] `herdr` installed, `which herdr` resolves
- [ ] `brew install fzf`
- [ ] `~/.config/herdr/config.toml` in place (§2)
- [ ] `hs` function added to `~/.zshrc`, then `source ~/.zshrc` (§3)
- [ ] `~/.config/ghostty/config` updated (§4)
- [ ] `~/.config/zed/tasks.json` updated (§5)
- [ ] tmux layout captured (§6a) and sessions rebuilt (§6b–c)
- [ ] `hs` lists the sessions; attach + detach (`` `s ``) works
- [ ] reboot test: `hs` → attach → layout restored (§7)
```
