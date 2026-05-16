## cmux Terminal Integration

When running inside cmux (detected via `CMUX_WORKSPACE_ID` environment variable):

- **Report progress** via `cmux set-progress <0.0-1.0> --label "text"` and `cmux clear-progress` when done
- **Show status** via `cmux set-status <key> <value>` and `cmux clear-status <key>` when done
- **Notify on completion** via `cmux notify --title "Title" --body "Body"`
- **Log milestones** via `cmux log --level <info|success|warning|error> --source "copilot" -- "message"`
- **Split panes** for parallel work via `cmux new-split right` then `cmux send --surface <ref> "command\n"`
- **Read output** from other surfaces via `cmux read-screen --surface <ref> --lines <n>`
- **Check orientation** via `cmux identify --json` before operating on other surfaces
- **Never send input** to surfaces you don't own — the user might be typing
- **Clean up** panes/surfaces you created when done
- When not in cmux, silently skip all cmux operations
