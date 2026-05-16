---
name: cmux
description: >
  cmux Terminal — Agent Integration. Use when orchestrating terminal sessions,
  running parallel commands, monitoring output, reporting progress, automating
  browsers, or managing multi-agent workflows inside cmux. Activate when
  CMUX_WORKSPACE_ID is set in the environment.
---

# cmux Agent Skill

cmux is a native macOS terminal built on Ghostty for AI coding agents. It provides
workspaces, split panes, a built-in WebKit browser, sidebar status/progress, and a
socket-based control API — all scriptable via the `cmux` CLI.

## Detection

```bash
# You are inside cmux when this env var is set:
echo "$CMUX_WORKSPACE_ID"
```

If `CMUX_WORKSPACE_ID` is set, the `cmux` CLI is on PATH and you can use all
commands below. If unset, **do not attempt any cmux operations** — fall back
to standard terminal behaviour.

**Remote SSH sessions:** When connected via `cmux ssh`, a relay daemon on the
remote host proxies cmux commands back to the local Mac. Detection env vars
are set, and commands like `set-progress`, `notify`, and `new-split` work
from inside SSH sessions. See [references/core.md](references/core.md) for details.

## Quick Orientation

```bash
cmux identify --json              # your current workspace, pane, surface refs
cmux tree --json                  # full window/workspace/pane/surface hierarchy
cmux list-workspaces              # all workspace tabs
cmux list-panes                   # panes in current workspace
cmux surface-health               # check surface readiness before automation
```

**Hierarchy:** Window → Workspace (sidebar tab) → Pane (split region) → Surface (terminal or browser tab)

**Refs:** Use short refs (`workspace:1`, `pane:2`, `surface:3`). UUIDs are accepted but refs are preferred. Commands default to the caller's workspace/surface when flags are omitted.

## Safety Rules

1. **Never send input to surfaces you don't own** — the user might be typing
2. **Always `cmux identify --json` before acting** on other surfaces
3. **Don't steal focus** unless explicitly asked
4. **Clean up** terminals and panes you created when your task is done
5. **Check `surface-health`** before sending to newly created surfaces
6. **Use `trigger-flash`** to visually indicate which surface you're operating on
7. **When not in cmux** (no `CMUX_WORKSPACE_ID`), silently skip all cmux operations

## Modules

This skill is organised into five reference modules for incremental adoption:

| Module | What it covers | Reference |
|--------|---------------|-----------|
| **Core** | Detection, hierarchy, handles, safety, settings | [references/core.md](references/core.md) |
| **Terminal** | Workspace/pane/surface lifecycle, send/read, focus | [references/terminal.md](references/terminal.md) |
| **Sidebar** | Progress, status, log, notifications | [references/sidebar.md](references/sidebar.md) |
| **Browser** | Built-in WebKit browser, snapshot/refs, interaction | [references/browser.md](references/browser.md) |
| **Patterns** | Multi-agent orchestration, fan-out, polling, E2E | [references/patterns.md](references/patterns.md) |

## Essential Commands (Quick Reference)

### Terminal Control

```bash
cmux new-workspace [--name <title>] [--command <text>]     # new workspace tab
cmux new-split <left|right|up|down>                        # split current pane
cmux send --surface <ref> "text\n"                         # send input (include \n)
cmux send-key --surface <ref> <key>                        # ctrl-c, enter, etc.
cmux read-screen --surface <ref> --lines <n>               # read terminal output
cmux close-surface --surface <ref>                         # clean up
```

### Progress & Notifications

```bash
cmux set-progress <0.0-1.0> --label "text"                 # sidebar progress bar
cmux clear-progress                                        # remove progress bar
cmux set-status <key> <value> [--icon <name>]              # sidebar status entry
cmux clear-status <key>                                    # remove status entry
cmux log --level <info|success|warning|error> --source <name> -- <message>
cmux notify --title "Title" --body "Body"                  # desktop notification
```

### Browser Automation

```bash
# Two-step open (reliable — don't use open-split --url directly)
cmux browser surface:1 open-split --direction right
sleep 1 && cmux browser surface:2 navigate "https://example.com"

cmux browser <surface> snapshot --interactive               # element refs (e1, e2...)
cmux browser <surface> click <selector> [--snapshot-after]  # operate + re-snapshot
cmux browser <surface> fill <selector> "text"               # form input
cmux browser <surface> screenshot [--out <path>]            # capture page
cmux browser <surface> wait --load-state complete           # wait for page load
```

### Markdown Viewer

```bash
cmux markdown open <path>                                  # live-reloading viewer
```

### Synchronisation

```bash
cmux wait-for [-S|--signal] <name> [--timeout <seconds>]   # signal-based sync
```

## Workflow Patterns

### Fan out parallel tasks

```bash
cmux new-split right
cmux send --surface surface:2 "npm run build\n"
cmux set-progress 0.5 --label "Building"
cmux read-screen --surface surface:2 --lines 20
```

### Report progress throughout a task

```bash
cmux set-progress 0.0 --label "Starting"
# ... work ...
cmux set-progress 0.5 --label "Halfway"
# ... work ...
cmux set-progress 1.0 --label "Done"
cmux notify --title "Complete" --body "Task finished"
cmux clear-progress
```

### Dev server + browser verification

```bash
cmux new-split right
cmux send --surface surface:2 "npm run dev\n"
sleep 3
cmux browser surface:1 open-split --direction down
sleep 1 && cmux browser surface:3 navigate "http://localhost:3000"
cmux browser surface:3 wait --load-state complete
cmux browser surface:3 screenshot --out /tmp/verify.png
```

See [references/patterns.md](references/patterns.md) for the complete pattern library.

## Platform Installation

- **Copilot CLI / Clawpilot:** See [install/copilot-cli.md](../../install/copilot-cli.md)
- **Claude Code:** See [install/claude-code.md](../../install/claude-code.md)

## Requirements

- macOS 14.0 or later
- cmux installed and running (`brew tap manaflow-ai/cmux && brew install --cask cmux`)
- Commands run inside a cmux terminal session (local or via `cmux ssh`)

## Verified Against

cmux CLI v0.63.2 — all commands in this skill have been verified against `cmux --help`.
