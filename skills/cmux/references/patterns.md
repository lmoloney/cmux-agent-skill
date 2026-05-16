# cmux Workflow Patterns

Reusable multi-agent and automation patterns for cmux. Each pattern includes a description, when to use it, and a complete bash example.

## Fan Out into Splits (Parallel Tasks, Single Workspace)

Use when you need to run multiple commands simultaneously and monitor their output.

```bash
# Create splits for parallel work
cmux new-split right
cmux new-split down

# Send commands to each surface
cmux send --surface surface:2 "npm run build\n"
cmux send --surface surface:3 "npm test -- --watch\n"

# Report progress
cmux set-status build "Running" --icon hammer --color "#1565C0"

# Check results from either surface
cmux read-screen --surface surface:2 --lines 20
cmux read-screen --surface surface:3 --lines 20

# Clean up when done
cmux set-status build "Done" --icon checkmark --color "#196F3D"
```

## Fan Out into Workspace Tabs (Isolated Environments)

Use when tasks need completely isolated environments (different directories, different projects).

```bash
cmux new-workspace --name "Backend Build" --command "cd ~/project/backend && npm run build"
cmux new-workspace --name "Frontend Build" --command "cd ~/project/frontend && npm run build"

# Colour-code workspaces for quick identification
cmux workspace-action --workspace workspace:2 --action set-color --color Blue
cmux workspace-action --workspace workspace:3 --action set-color --color Green
```

## Subagent Orchestration

Use when spawning multiple AI agents (Claude Code, Copilot CLI, etc.) in parallel.

```bash
# Create panes for each agent
cmux new-split right
cmux new-split down

# Launch agents in each surface
cmux send --surface surface:2 "claude 'implement auth module'\n"
cmux send --surface surface:3 "claude 'write unit tests for auth'\n"

# Label each surface
cmux rename-tab --surface surface:2 "Agent: Auth"
cmux rename-tab --surface surface:3 "Agent: Tests"

# Monitor progress by polling output
cmux read-screen --surface surface:2 --lines 50
cmux read-screen --surface surface:3 --lines 50

# Interrupt a stuck agent
cmux send-key --surface surface:2 ctrl+c
```

## Output Polling with Backoff

Use when waiting for a long-running command to finish in another surface.

```bash
# Start the command
cmux send --surface surface:2 "npm run build 2>&1\n"

# Poll with increasing intervals
for i in 5 10 15 30; do
  sleep "$i"
  output=$(cmux read-screen --surface surface:2 --lines 10)
  if echo "$output" | grep -q "Build complete\|error\|Error"; then
    break
  fi
done
```

## Signal-Based Synchronisation

Use when you need precise coordination between surfaces (more reliable than polling).

```bash
# Surface A: do work, then signal when done
cmux send --surface surface:2 "npm run build && cmux wait-for --signal build-done\n"

# Surface B: wait for the signal
cmux wait-for build-done --timeout 300
echo "Build finished, proceeding..."
```

## Dev Server + Browser E2E Verification

Use when building a web app and wanting to verify it visually without leaving cmux.

```bash
# Start dev server in a split
cmux new-split right
cmux send --surface surface:2 "npm run dev\n"
sleep 3  # wait for server to start

# Open browser in another split (two-step for reliability)
cmux browser surface:1 open-split --direction down
sleep 1
cmux browser surface:3 navigate "http://localhost:3000"

# Wait for page to load
cmux browser surface:3 wait --load-state complete

# Take a snapshot and verify
cmux browser surface:3 snapshot --compact
cmux browser surface:3 get text "h1"
cmux browser surface:3 screenshot --out /tmp/app-screenshot.png

# Interact with the page
cmux browser surface:3 fill "#search" "test query"
cmux browser surface:3 click "button[type=submit]"
cmux browser surface:3 wait --selector ".results"
cmux browser surface:3 get text ".results"
```

## Markdown Viewer for Live Task Progress

Use when you want visible, real-time progress tracking during multi-step tasks.

```bash
# Create a task plan file
cat > /tmp/task-plan.md << 'EOF'
# Task Progress

- [ ] Step 1: Set up project structure
- [ ] Step 2: Implement core logic
- [ ] Step 3: Write tests
- [ ] Step 4: Run linting
- [ ] Step 5: Build and verify
EOF

# Open the markdown viewer in a split
cmux markdown open /tmp/task-plan.md

# As you complete each step, update the file — the viewer auto-refreshes
sed -i '' 's/- \[ \] Step 1/- [x] Step 1/' /tmp/task-plan.md
# ... do step 1 work ...
sed -i '' 's/- \[ \] Step 2/- [x] Step 2/' /tmp/task-plan.md
# ... etc
```

The viewer watches the file for changes and updates in real time. Supports headings, code blocks, tables, lists, checkboxes, bold/italic, and links.

## Run Tests, Read Failures, Fix, Re-Run

Use for iterative test-driven development across panes.

```bash
# Run tests in a split
cmux new-split right
cmux send --surface surface:2 "npm test 2>&1\n"

# Wait, then read output
sleep 10
cmux read-screen --surface surface:2 --lines 50

# Fix code in your pane based on the test output
# ... make changes ...

# Re-run tests
cmux send --surface surface:2 "npm test 2>&1\n"
```

## Progress Reporting Throughout a Task

Use to keep the user informed during multi-step tasks via the sidebar.

```bash
cmux set-progress 0.0 --label "Starting"
cmux log --level info --source "agent" -- "Beginning task: implement auth module"

# Step 1
cmux set-progress 0.2 --label "Creating files"
cmux set-status task "Creating auth module" --icon doc
# ... work ...

# Step 2
cmux set-progress 0.5 --label "Writing implementation"
cmux set-status task "Implementing JWT validation" --icon gear
# ... work ...

# Step 3
cmux set-progress 0.8 --label "Running tests"
cmux set-status task "Running test suite" --icon hammer
# ... work ...

# Done
cmux set-progress 1.0 --label "Complete"
cmux set-status task "✓ Auth module complete" --icon checkmark --color "#196F3D"
cmux log --level success --source "agent" -- "Auth module: 3 files created, 12 tests passing"
cmux notify --title "Task Complete" --body "Auth module implemented successfully"

# Clean up sidebar
cmux clear-progress
cmux clear-status task
```
