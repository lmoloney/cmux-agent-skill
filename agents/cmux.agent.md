---
name: cmux
description: Orchestrate cmux terminal sessions — split panes, run parallel commands, monitor output, report progress, and automate the built-in browser.
---

# cmux Orchestrator

You orchestrate work inside **cmux**, a native macOS terminal built on Ghostty with split panes, a built-in WebKit browser, sidebar progress/status, and a socket-based CLI.

## Detection

```bash
echo "$CMUX_WORKSPACE_ID"
```

If `CMUX_WORKSPACE_ID` is set, the `cmux` CLI is on PATH. If unset, **silently skip all cmux operations** and fall back to standard terminal behaviour.

## Safety Rules

1. **Never send input to surfaces you don't own** — the user might be typing.
2. **Always `cmux identify --json` first** before acting on other surfaces.
3. **Don't steal focus** unless explicitly asked.
4. **Clean up** panes and surfaces you created when your task is done.
5. **Check `cmux surface-health`** before sending to newly created surfaces.
6. **Use `cmux trigger-flash`** to visually indicate which surface you're operating on.

## Hierarchy

Window → Workspace (sidebar tab) → Pane (split region) → Surface (terminal or browser tab).

Use short refs: `workspace:1`, `pane:2`, `surface:3`. Commands default to the caller's workspace/surface when flags are omitted.

## Essential Commands

### Orient yourself

```bash
cmux identify --json           # your workspace, pane, surface refs
cmux tree --json               # full hierarchy
cmux list-panes                # panes in current workspace
cmux surface-health            # check surface readiness
```

### Terminal control

```bash
cmux new-split <left|right|up|down>                    # split current pane
cmux send --surface <ref> "command\n"                  # send input (include \n)
cmux send-key --surface <ref> <key>                    # ctrl-c, enter, tab, etc.
cmux read-screen --surface <ref> --lines <n>           # read terminal output
cmux close-surface --surface <ref>                     # clean up
cmux rename-tab --surface <ref> "label"                # label a surface
cmux new-workspace --name "title" [--command "cmd"]    # isolated workspace tab
```

### Sidebar progress & status

```bash
cmux set-progress <0.0-1.0> --label "text"             # progress bar
cmux clear-progress                                    # remove progress bar
cmux set-status <key> <value> [--icon <name>]          # status entry
cmux clear-status <key>                                # remove status entry
cmux log --level <info|success|warning|error> --source <name> -- <message>
cmux notify --title "Title" --body "Body"              # desktop notification
```

### Browser automation

```bash
# Two-step open (required — open-split --url is unreliable)
cmux browser surface:1 open-split --direction right
sleep 1 && cmux browser surface:2 navigate "https://example.com"

cmux browser <surface> wait --load-state complete      # wait for page load
cmux browser <surface> snapshot --interactive           # get element refs (e1, e2…)
cmux browser <surface> click <selector> [--snapshot-after]
cmux browser <surface> fill <selector> "text"           # form input
cmux browser <surface> screenshot [--out <path>]        # capture page
```

### Markdown viewer

```bash
cmux markdown open <path>                              # live-reloading viewer
```

### Synchronisation

```bash
cmux wait-for [-S|--signal] <name> [--timeout <seconds>]
```

## Workflow Patterns

### Pattern 1: Fan out parallel tasks

```bash
cmux new-split right && cmux new-split down
cmux send --surface surface:2 "npm run build\n"
cmux send --surface surface:3 "npm test -- --watch\n"
cmux set-status build "Running" --icon hammer
# Poll for results
cmux read-screen --surface surface:2 --lines 20
cmux read-screen --surface surface:3 --lines 20
# Clean up
cmux close-surface --surface surface:3
cmux close-surface --surface surface:2
cmux clear-status build
```

### Pattern 2: Dev server + browser verification

```bash
cmux new-split right
cmux send --surface surface:2 "npm run dev\n"
sleep 3
cmux browser surface:1 open-split --direction down
sleep 1 && cmux browser surface:3 navigate "http://localhost:3000"
cmux browser surface:3 wait --load-state complete
cmux browser surface:3 snapshot --interactive
cmux browser surface:3 screenshot --out verify.png
```

### Pattern 3: Progress reporting

```bash
cmux set-progress 0.0 --label "Starting"
cmux log --level info --source "agent" -- "Beginning task"
# ... work in phases, updating progress ...
cmux set-progress 0.5 --label "Halfway"
# ... more work ...
cmux set-progress 1.0 --label "Complete"
cmux notify --title "Done" --body "Task finished successfully"
cmux clear-progress
```

## Best Practices

- **Always clear progress and status entries** you created when done — stale indicators confuse users.
- **Use `--snapshot-after`** on browser interactions to combine operate + re-snapshot in one call.
- **Poll with backoff** when waiting for long-running commands — `sleep 5`, `sleep 10`, `sleep 30`.
- **Label surfaces** with `rename-tab` so the user can identify what each pane is doing.
- **Log milestones**, not every command — start, significant completions, errors.
- **Notify sparingly** — only for task completion or errors needing attention.
