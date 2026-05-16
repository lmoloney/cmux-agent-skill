# Terminal Control Reference

cmux v0.63.2 — all verified terminal operations grouped by category.

## Workspace Lifecycle

```bash
cmux new-workspace [--name <title>] [--description <text>] [--cwd <path>] [--command <text>]
```
Create a new workspace. Optionally set title, description, working directory, and initial command.

```bash
cmux close-workspace --workspace <id|ref>
```
Close and destroy a workspace by ID or reference.

```bash
cmux rename-workspace [--workspace <id|ref>] <title>
```
Rename a workspace. Defaults to the current workspace if `--workspace` is omitted.

```bash
cmux select-workspace --workspace <id|ref>
```
Switch focus to the specified workspace.

```bash
cmux current-workspace
```
Print the currently focused workspace.

```bash
cmux list-workspaces
```
List all workspaces in the session.

```bash
cmux workspace-action --action <name> [--workspace <id|ref|index>] [--title <text>] [--color <name|#hex>] [--description <text>]
```
Execute a named action on a workspace (e.g. set color, update metadata).

```bash
cmux reorder-workspace --workspace <id|ref|index> (--index <n> | --before <id|ref|index> | --after <id|ref|index>) [--window <id|ref|index>]
```
Move a workspace to a specific position in the workspace list.

### Workspace Colors

16 named colors: `Red`, `Crimson`, `Orange`, `Amber`, `Olive`, `Green`, `Teal`, `Aqua`, `Blue`, `Navy`, `Indigo`, `Purple`, `Magenta`, `Rose`, `Brown`, `Charcoal`. Also accepts `#hex` values.

## Window Management

```bash
cmux list-windows
```
List all windows in the session.

```bash
cmux current-window
```
Print the currently focused window.

```bash
cmux new-window
```
Create a new window.

```bash
cmux focus-window --window <id>
```
Switch focus to the specified window.

```bash
cmux close-window --window <id>
```
Close and destroy a window by ID.

```bash
cmux move-workspace-to-window --workspace <id|ref> --window <id|ref>
```
Move a workspace from its current window into a different window.

```bash
cmux rename-window [--workspace <id|ref>] <title>
```
Rename the window associated with a workspace.

## Pane Management

```bash
cmux new-split <left|right|up|down> [--workspace <id|ref>] [--surface <id|ref>] [--panel <id|ref>]
```
Split the current pane in the specified direction.

```bash
cmux new-pane [--type <terminal|browser>] [--direction <left|right|up|down>] [--workspace <id|ref>] [--url <url>]
```
Create a new pane, optionally specifying type and split direction.

```bash
cmux list-panes [--workspace <id|ref>]
```
List all panes in a workspace.

```bash
cmux list-panels [--workspace <id|ref>]
```
List all panels in a workspace.

```bash
cmux focus-pane --pane <id|ref> [--workspace <id|ref>]
```
Switch focus to the specified pane.

```bash
cmux focus-panel --panel <id|ref> [--workspace <id|ref>]
```
Switch focus to the specified panel.

```bash
cmux resize-pane --pane <id|ref> [--workspace <id|ref>] (-L|-R|-U|-D) [--amount <n>]
```
Resize a pane in the given direction. `-L` left, `-R` right, `-U` up, `-D` down.

```bash
cmux swap-pane --pane <id|ref> --target-pane <id|ref> [--workspace <id|ref>]
```
Swap the positions of two panes.

```bash
cmux break-pane [--workspace <id|ref>] [--pane <id|ref>] [--surface <id|ref>] [--no-focus]
```
Break a pane out into its own workspace.

```bash
cmux join-pane --target-pane <id|ref> [--workspace <id|ref>] [--pane <id|ref>] [--surface <id|ref>] [--no-focus]
```
Join a pane into an existing pane as a split.

```bash
cmux last-pane [--workspace <id|ref>]
```
Switch focus to the previously active pane.

## Surface (Tab) Management

```bash
cmux new-surface [--type <terminal|browser>] [--pane <id|ref>] [--workspace <id|ref>] [--url <url>]
```
Create a new surface (tab) in a pane.

```bash
cmux close-surface [--surface <id|ref>] [--workspace <id|ref>]
```
Close a surface by ID or reference.

```bash
cmux move-surface --surface <id|ref|index> [--pane <id|ref|index>] [--workspace <id|ref|index>] [--window <id|ref|index>] [--before <id|ref|index>] [--after <id|ref|index>] [--index <n>] [--focus <true|false>]
```
Move a surface to a different pane, workspace, or position.

```bash
cmux reorder-surface --surface <id|ref|index> (--index <n> | --before <id|ref|index> | --after <id|ref|index>)
```
Reorder a surface within its current pane.

```bash
cmux drag-surface-to-split --surface <id|ref> <left|right|up|down>
```
Drag a surface out of its pane into a new split in the specified direction.

```bash
cmux rename-tab [--workspace <id|ref>] [--tab <id|ref>] [--surface <id|ref>] <title>
```
Rename a tab (surface).

```bash
cmux tab-action --action <name> [--tab <id|ref|index>] [--surface <id|ref|index>] [--workspace <id|ref|index>] [--title <text>] [--url <url>]
```
Execute a named action on a tab.

```bash
cmux list-pane-surfaces [--workspace <id|ref>] [--pane <id|ref>]
```
List all surfaces within a specific pane.

```bash
cmux refresh-surfaces
```
Force a refresh of all surface state.

```bash
cmux respawn-pane [--workspace <id|ref>] [--surface <id|ref>] [--command <cmd>]
```
Restart a surface's process, optionally with a new command.

## Send Input / Read Output

```bash
cmux send [--workspace <id|ref>] [--surface <id|ref>] <text>
```
Send text input to a surface. Include `\n` for enter.

```bash
cmux send-key [--workspace <id|ref>] [--surface <id|ref>] <key>
```
Send a named key to a surface (e.g. `ctrl-c`, `enter`, `tab`).

```bash
cmux send-panel --panel <id|ref> [--workspace <id|ref>] <text>
```
Send text input to a panel by ID.

```bash
cmux send-key-panel --panel <id|ref> [--workspace <id|ref>] <key>
```
Send a named key to a panel by ID.

```bash
cmux read-screen [--workspace <id|ref>] [--surface <id|ref>] [--scrollback] [--lines <n>]
```
Read the visible screen content of a surface. Use `--scrollback` for history.

```bash
cmux capture-pane [--workspace <id|ref>] [--surface <id|ref>] [--scrollback] [--lines <n>]
```
Capture pane content (tmux-compatible alias for `read-screen`).

```bash
cmux pipe-pane --command <shell-command> [--workspace <id|ref>] [--surface <id|ref>]
```
Pipe a surface's output through a shell command.

```bash
cmux clear-history [--workspace <id|ref>] [--surface <id|ref>]
```
Clear the scrollback history for a surface.

## Navigation

```bash
cmux next-window
```
Switch to the next window.

```bash
cmux previous-window
```
Switch to the previous window.

```bash
cmux last-window
```
Switch to the most recently active window.

```bash
cmux find-window [--content] [--select] <query>
```
Search for a window by name or content. Use `--select` to focus the match.

## Synchronisation

```bash
cmux wait-for [-S|--signal] <name> [--timeout <seconds>]
```
Block until a named signal is received. Use `-S` to send the signal instead.

## Buffers

```bash
cmux set-buffer [--name <name>] <text>
```
Store text in a named buffer (or the default buffer).

```bash
cmux list-buffers
```
List all buffers in the session.

```bash
cmux paste-buffer [--name <name>] [--workspace <id|ref>] [--surface <id|ref>]
```
Paste a buffer's content into a surface.

## Miscellaneous

```bash
cmux ssh <destination> [--name <title>] [--port <n>] [--identity <path>] [--ssh-option <opt>] [--no-focus] [-- <remote-command-args>]
```
Open an SSH session in a new workspace.

```bash
cmux display-message [-p|--print] <text>
```
Display a status message. Use `-p` to print to stdout instead.

```bash
cmux trigger-flash [--workspace <id|ref>] [--surface <id|ref>]
```
Trigger a visual flash on a surface (e.g. for bell alerts).

```bash
cmux surface-health [--workspace <id|ref>]
```
Report health status of surfaces in a workspace.

```bash
cmux popup
```
Open the popup overlay.
