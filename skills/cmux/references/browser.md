# Browser Automation

cmux built-in WebKit browser automation. All commands verified against cmux v0.63.2.

All browser commands use the form: `cmux browser <surface> <subcommand> [args...]`

## Key Concepts

- **WebKit engine** — cmux uses WKWebView, NOT Chromium. No Chrome DevTools Protocol features (viewport emulation, network interception, screencast).
- **Snapshot + element refs** — `snapshot --interactive` assigns refs (e1, e2, e3…) to every interactive element. Operate on refs directly — no CSS selector guessing.
- **Refs invalidate after DOM changes** — clicks, form submissions, and navigation all invalidate refs. Use `--snapshot-after` on the operation to combine operate + re-snapshot in one command.
- **Two-step open** — `open-split --url` is unreliable (URLs often fail to load on initial creation). Always open the surface first, then navigate.

## Opening Browser Surfaces

**IMPORTANT:** Always use the two-step approach — `open-split --url` is unreliable.

```bash
# Two-step open (reliable)
cmux browser surface:1 open-split --direction right
sleep 1 && cmux browser surface:2 navigate "https://example.com"

# Open in existing surface
cmux browser <surface> open [url]
cmux browser <surface> navigate <url>
```

## Navigation

```bash
cmux browser <surface> navigate <url> [--snapshot-after]
cmux browser <surface> back [--snapshot-after]
cmux browser <surface> forward [--snapshot-after]
cmux browser <surface> reload [--snapshot-after]
cmux browser <surface> url                    # get current URL (alias: get-url)
cmux browser <surface> get title
```

## Snapshot and Element Refs

The killer feature. Assigns compact refs (e1, e2, e3…) to every interactive element — no CSS selector guessing required.

```bash
cmux browser <surface> snapshot [--interactive|-i] [--cursor] [--compact] [--max-depth <n>] [--selector <css>]
```

After any DOM-changing operation, refs are invalidated. Use `--snapshot-after` on the operation to combine operate + re-snapshot in one command.

## Element Interaction

```bash
cmux browser <surface> click <selector> [--snapshot-after]
cmux browser <surface> dblclick <selector> [--snapshot-after]
cmux browser <surface> hover <selector> [--snapshot-after]
cmux browser <surface> focus <selector> [--snapshot-after]
cmux browser <surface> check <selector> [--snapshot-after]
cmux browser <surface> uncheck <selector> [--snapshot-after]
cmux browser <surface> scroll-into-view <selector> [--snapshot-after]
cmux browser <surface> scroll [--selector <css>] [--dx <n>] [--dy <n>] [--snapshot-after]
cmux browser <surface> highlight <selector>
```

## Form Input

```bash
cmux browser <surface> type <selector> <text> [--snapshot-after]        # appends text
cmux browser <surface> fill <selector> [text] [--snapshot-after]        # clears first, empty clears input
cmux browser <surface> press <key> [--snapshot-after]                   # Enter, Tab, Escape, etc.
cmux browser <surface> keydown <key> [--snapshot-after]
cmux browser <surface> keyup <key> [--snapshot-after]
cmux browser <surface> select <selector> <value> [--snapshot-after]     # dropdown
```

## DOM Inspection

```bash
cmux browser <surface> get text <selector>
cmux browser <surface> get html <selector>
cmux browser <surface> get value <selector>
cmux browser <surface> get attr <selector> --attr <name>
cmux browser <surface> get count <selector>
cmux browser <surface> get box <selector>
cmux browser <surface> get styles <selector>
cmux browser <surface> is visible <selector>
cmux browser <surface> is enabled <selector>
cmux browser <surface> is checked <selector>
```

## Wait Patterns

```bash
cmux browser <surface> wait [--selector <css>] [--text <text>] [--url-contains <text>] [--load-state <interactive|complete>] [--function <js>] [--timeout-ms <ms>]
```

## JavaScript and Screenshots

```bash
cmux browser <surface> eval <script>
cmux browser <surface> screenshot [--out <path>] [--json]
```

## Find Elements (Locators)

```bash
cmux browser <surface> find role <role> [--name <name>]
cmux browser <surface> find text "text" [--exact]
cmux browser <surface> find label "label" [--exact]
cmux browser <surface> find placeholder "text" [--exact]
cmux browser <surface> find alt "text"
cmux browser <surface> find title "text"
cmux browser <surface> find testid "id"
cmux browser <surface> find first <selector>
cmux browser <surface> find last <selector>
cmux browser <surface> find nth <index> <selector>
```

## Frames

```bash
cmux browser <surface> frame <selector>     # switch to iframe
cmux browser <surface> frame main           # switch back to main frame
```

## Dialogs and Downloads

```bash
cmux browser <surface> dialog <accept|dismiss> [text]
cmux browser <surface> download [wait] [--path <path>] [--timeout-ms <ms>]
```

## Console and Errors

```bash
cmux browser <surface> console list
cmux browser <surface> console clear
cmux browser <surface> errors list
cmux browser <surface> errors clear
```

## Tabs

```bash
cmux browser <surface> tab new [<url>]
cmux browser <surface> tab list
cmux browser <surface> tab switch <index>
cmux browser <surface> tab close [<index>]
```

## Cookies

```bash
cmux browser <surface> cookies get [--domain <d>]
cmux browser <surface> cookies set <name> <value>
cmux browser <surface> cookies clear
```

## Storage

```bash
cmux browser <surface> storage local get [<key>]
cmux browser <surface> storage local set <key> <val>
cmux browser <surface> storage local clear
cmux browser <surface> storage session get [<key>]
cmux browser <surface> storage session set <key> <val>
cmux browser <surface> storage session clear
```

## Script Injection and Styling

```bash
cmux browser <surface> addinitscript <script>    # runs on every navigation
cmux browser <surface> addscript <script>         # runs once
cmux browser <surface> addstyle <css>
```

## State Persistence

```bash
cmux browser <surface> state save <path>
cmux browser <surface> state load <path>
```

## Browser Surface Identity

```bash
cmux browser <surface> identify [--surface <id|ref|index>]
```
