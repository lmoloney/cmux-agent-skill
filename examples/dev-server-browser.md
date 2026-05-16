# Dev Server + Browser Verification

Start a Next.js dev server, open it in cmux's built-in browser, verify the page renders, interact with it, and capture a screenshot.

**Scenario:** You've made changes to a Next.js app and want to visually verify the homepage renders correctly, fill in a search form, and confirm results appear.

## 1. Start the Dev Server

```bash
# Confirm we're in cmux
cmux identify --json

# Create a split for the dev server
cmux new-split right
cmux rename-tab --surface surface:2 "Dev Server"
cmux set-status server "Starting..." --icon gear --color "#1565C0"

# Start Next.js dev server
cmux send --surface surface:2 "cd ~/projects/my-app && npm run dev\n"

# Wait for the server to be ready
cmux set-progress 0.2 --label "Waiting for dev server"
sleep 5

# Verify it started — look for the "ready" message
server_output=$(cmux read-screen --surface surface:2 --lines 15)
if echo "$server_output" | grep -q "Ready in\|ready on\|localhost:3000"; then
  cmux set-status server "Running on :3000" --icon checkmark --color "#196F3D"
  cmux log --level success --source "server" -- "Dev server ready on localhost:3000"
else
  # Wait a bit longer for slow starts
  sleep 5
  cmux read-screen --surface surface:2 --lines 15
fi
```

## 2. Open the Browser (Two-Step Approach)

**Important:** Always use the two-step approach. `open-split --url` is unreliable — the URL often fails to load on initial surface creation.

```bash
# Step 1: Open a browser split (no URL yet)
cmux browser surface:1 open-split --direction down
cmux set-progress 0.4 --label "Opening browser"

# Step 2: Wait for the browser surface to initialise, then navigate
sleep 1
cmux browser surface:3 navigate "http://localhost:3000"
```

Layout after setup:

```
┌─────────────────┬─────────────────┐
│  surface:1      │ surface:2       │
│  (agent)        │ Dev Server      │
├─────────────────┤ (terminal)      │
│  surface:3      │                 │
│  (browser)      │                 │
└─────────────────┴─────────────────┘
```

## 3. Wait for Page Load

```bash
# Wait for the page to fully load
cmux browser surface:3 wait --load-state complete --timeout-ms 10000
cmux set-progress 0.5 --label "Page loaded"

# Verify we're on the right page
cmux browser surface:3 url
cmux browser surface:3 get title
```

## 4. Take Snapshot and Verify Content

```bash
# Get a structural snapshot of the page
cmux browser surface:3 snapshot --interactive

# Check for expected content
page_title=$(cmux browser surface:3 get text "h1")
echo "Page heading: $page_title"

# Verify specific elements exist
cmux browser surface:3 is visible "nav"
cmux browser surface:3 is visible "main"
cmux browser surface:3 get text "footer"

cmux log --level info --source "verify" -- "Page loaded with heading: $page_title"
```

## 5. Interact — Fill a Form and Submit

```bash
cmux set-progress 0.7 --label "Testing interaction"

# Take an interactive snapshot to get element refs
cmux browser surface:3 snapshot --interactive
# Output shows refs like:
#   [e1] <input placeholder="Search...">
#   [e2] <button type="submit">Search</button>

# Fill the search input (clears existing text first)
cmux browser surface:3 fill "input[placeholder='Search...']" "nextjs routing"

# Click the search button and re-snapshot to see results
cmux browser surface:3 click "button[type='submit']" --snapshot-after

# Wait for results to appear
cmux browser surface:3 wait --selector "[data-testid='search-results']" --timeout-ms 5000

# Read the results
cmux browser surface:3 get text "[data-testid='search-results']"
cmux log --level success --source "verify" -- "Search returned results for 'nextjs routing'"
```

## 6. Screenshot for Visual Verification

```bash
cmux set-progress 0.9 --label "Capturing screenshot"

# Capture the final state
cmux browser surface:3 screenshot --out screenshots/dev-server-verify.png

cmux log --level success --source "verify" -- "Screenshot saved to screenshots/dev-server-verify.png"
```

## 7. Cleanup

```bash
# Report completion
cmux set-progress 1.0 --label "Verification complete"
cmux notify --title "Browser Verification" --body "Dev server verified — page renders correctly"

# Close the browser surface
cmux close-surface --surface surface:3

# Stop the dev server
cmux send-key --surface surface:2 ctrl-c
sleep 1
cmux close-surface --surface surface:2

# Clean up sidebar
cmux clear-progress
cmux clear-status server
```

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Browser shows blank page | Use two-step open — never `open-split --url`. Wait 1s between open and navigate. |
| `wait --load-state` times out | The server may not be ready. Read the dev server surface output to check for errors. |
| Snapshot shows no elements | The page may still be hydrating. Add `sleep 2` before snapshot, or `wait --selector "main"`. |
| `click` has no effect | Refs invalidate after DOM changes. Always use `--snapshot-after` and operate on fresh refs. |
| Screenshots are blank | WebKit needs the surface to be visible. Don't minimise the cmux window during capture. |

## Tips

- **Use `--snapshot-after`** on every interaction to get fresh element refs without a separate snapshot call.
- **Use `wait --selector`** instead of `sleep` when waiting for dynamic content — it's more reliable and faster.
- **Use `eval`** for complex JavaScript checks: `cmux browser surface:3 eval "document.querySelectorAll('.card').length"`.
- **Check console errors** after loading: `cmux browser surface:3 console list` reveals JavaScript errors the snapshot won't show.
- **For auth-gated pages**, use `cmux browser surface:3 storage local set token "..."` or `cookies set` to inject credentials before navigating.
