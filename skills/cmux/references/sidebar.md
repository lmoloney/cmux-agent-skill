# Sidebar — Progress & Notifications

Reference for cmux sidebar features: status entries, progress bars, log messages, and desktop notifications. Verified against cmux v0.63.2.

## Status Entries

Key-value pairs shown in the sidebar. Use for showing what the agent is currently doing.

```bash
cmux set-status <key> <value> [--icon <name>] [--color <#hex>]
cmux clear-status <key>
cmux list-status
```

Icons: standard SF Symbols names — `hammer`, `checkmark`, `xmark`, `gear`, `doc`, `folder`, etc.

```bash
# Show build in progress
cmux set-status build "Compiling..." --icon hammer --color "#1565C0"

# Update to done
cmux set-status build "✓ Done" --icon checkmark --color "#196F3D"

# Clean up when finished
cmux clear-status build
```

## Progress Bar

Shows a progress bar in the sidebar. Use for tasks with measurable completion.

```bash
cmux set-progress <0.0-1.0> --label "text"
cmux clear-progress
```

Value is a float from 0.0 (empty) to 1.0 (full).

```bash
cmux set-progress 0.0 --label "Starting build"
cmux set-progress 0.33 --label "Compiling"
cmux set-progress 0.66 --label "Running tests"
cmux set-progress 1.0 --label "Complete"
cmux clear-progress
```

## Log Messages

Structured log entries shown in the sidebar log panel.

```bash
cmux log --level <info|success|warning|error> --source <name> -- <message>
cmux list-log
cmux clear-log
```

Levels: `info` (neutral), `success` (green), `warning` (yellow), `error` (red).

```bash
cmux log --level info --source "agent" -- "Starting task: implement auth module"
cmux log --level success --source "agent" -- "Auth module complete, 12 tests passing"
cmux log --level warning --source "agent" -- "Deprecated API detected in auth.ts"
cmux log --level error --source "agent" -- "Build failed: missing dependency"
```

## Desktop Notifications

Native macOS notifications. Use sparingly — for task completion or errors that need attention.

```bash
cmux notify --title <text> [--subtitle <text>] [--body <text>] [--workspace <id|ref>] [--surface <id|ref>]
cmux list-notifications
cmux clear-notifications
```

```bash
# Task completed successfully
cmux notify --title "Build Complete" --body "All 47 tests passed"

# Error requiring attention
cmux notify --title "Error" --subtitle "Build Failed" --body "TypeScript compilation error in auth.ts:42"
```

## Sidebar State (Read-Back)

Read all sidebar metadata for a workspace.

```bash
cmux sidebar-state [--workspace <id|ref>]
```

Returns: tab ID, color, cwd, focused_cwd, focused_panel, git_branch, PR info, ports, status entries, progress, log entries.

## Best Practices for Agents

1. **Always clear progress when done** — stale progress bars confuse users.
2. **Use status for current activity, progress for measurable tasks** — don't mix them.
3. **Log key milestones** — start, significant completions, errors. Not every command.
4. **Notify only for completion or errors** — desktop notifications are interruptive.
5. **Use descriptive status keys** — `build`, `test`, `lint` not `step1`, `step2`.
6. **Clear status entries you created** — don't leave stale entries.
