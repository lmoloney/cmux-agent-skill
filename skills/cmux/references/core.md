# cmux Core Reference

## Detection

Check whether you're running inside cmux before issuing any cmux commands.

```bash
if [ -n "$CMUX_WORKSPACE_ID" ]; then
  # cmux CLI is on PATH — safe to use
else
  # NOT in cmux — skip all cmux operations silently
fi
```

When `CMUX_WORKSPACE_ID` is set, cmux also exposes:

| Variable | Purpose |
|----------|---------|
| `CMUX_WORKSPACE_ID` | Current workspace UUID |
| `CMUX_SURFACE_ID` | Current surface UUID |
| `CMUX_SOCKET_PATH` | IPC socket for the cmux daemon |
| `CMUX_TAB_ID` | Current tab identifier |
| `CMUX_PANEL_ID` | Current panel identifier |

**If `CMUX_WORKSPACE_ID` is unset, do NOT attempt any cmux commands.** Fall back to standard terminal behaviour.

## Hierarchy

cmux uses a 4-tier resource model:

```
Window          ← top-level macOS window
└── Workspace   ← sidebar tab within a window
    └── Pane    ← split region within a workspace
        └── Surface  ← terminal or browser tab within a pane
```

- **Window** — one per macOS window. Contains one or more workspaces.
- **Workspace** — a named sidebar tab. Contains one or more panes.
- **Pane** — a split region (horizontal/vertical). Contains one or more surfaces.
- **Surface** — a single terminal session or browser tab. The unit you send input to.

## Handle Model

Resources are referenced by short refs:

| Format | Example | Notes |
|--------|---------|-------|
| `window:<n>` | `window:1` | Top-level window |
| `workspace:<n>` | `workspace:2` | Sidebar tab |
| `pane:<n>` | `pane:3` | Split region |
| `surface:<n>` | `surface:4` | Terminal or browser tab |
| `tab:<n>` | `tab:1` | Accepted by tab-related commands |

UUIDs are accepted as inputs but short refs are preferred for readability.

```bash
cmux list-workspaces --id-format uuids   # output UUIDs instead of short refs
cmux list-workspaces --id-format both    # output both formats
```

Use `--id-format` when you need UUIDs for programmatic correlation with env vars.

## Quick Orientation

### Get caller context

```bash
cmux identify --json
```

Returns the workspace, surface, and pane refs for the calling terminal. Run this first to know where you are.

### Full hierarchy

```bash
cmux tree --json
```

Dumps the complete window → workspace → pane → surface tree. Use to discover what's running.

### List resources

```bash
cmux list-workspaces                       # all workspaces across windows
cmux list-panes                            # panes in the current workspace
cmux list-pane-surfaces --pane pane:1      # surfaces inside a specific pane
```

### Capabilities and health

```bash
cmux capabilities        # feature flags for this cmux version
cmux surface-health      # readiness state of surfaces (ready, busy, etc.)
```

Check `surface-health` before sending input to a newly created surface — it may still be initialising.

## Safety Rules

> **These are non-negotiable.** Violating them risks destroying user work.

1. **NEVER send input to surfaces you don't own.** The user might be mid-keystroke. Always verify ownership before acting.
2. **Always orient first.** Run `cmux identify --json` before operating on other surfaces.
3. **Don't steal focus** unless the user explicitly asks you to switch their view.
4. **Clean up after yourself.** Close terminals and panes you created when your task is done.
5. **Wait for readiness.** Run `cmux surface-health` before sending to surfaces after creation — they may not be ready yet.
6. **Signal your presence.** Use `cmux trigger-flash` to visually indicate which surface you're operating on.
7. **Degrade silently.** When `CMUX_WORKSPACE_ID` is unset, skip all cmux operations — no errors, no warnings.

## Settings and Docs

```bash
cmux docs settings       # prints docs URL, schema URL, and config file paths
cmux settings path       # prints the cmux.json location
cmux settings            # opens the settings UI
cmux reload-config       # reloads cmux.json AND ghostty config without restart
```
