# Parallel Builds

Run frontend and backend builds simultaneously, track progress in the sidebar, verify results, and clean up.

**Scenario:** A monorepo with `packages/frontend` (Vite + React) and `packages/backend` (TypeScript + Node). Both need to build before deployment.

## 1. Orient and Create Splits

```bash
# Confirm we're in cmux
cmux identify --json

# Create two splits: one for each build
cmux new-split right
cmux new-split down

# Label them so the user knows what's what
cmux rename-tab --surface surface:2 "Frontend Build"
cmux rename-tab --surface surface:3 "Backend Build"
```

Layout after setup:

```
┌─────────────────┬─────────────────┐
│                 │ surface:2       │
│  surface:1      │ Frontend Build  │
│  (agent)        ├─────────────────┤
│                 │ surface:3       │
│                 │ Backend Build   │
└─────────────────┴─────────────────┘
```

## 2. Check Surface Readiness

```bash
# Wait for shells to initialise in the new surfaces
cmux surface-health

# Verify both are ready before sending commands
cmux read-screen --surface surface:2 --lines 1
cmux read-screen --surface surface:3 --lines 1
```

## 3. Launch Builds

```bash
# Set initial progress and status
cmux set-progress 0.1 --label "Starting builds"
cmux set-status frontend "Building..." --icon hammer --color "#1565C0"
cmux set-status backend "Building..." --icon hammer --color "#1565C0"
cmux log --level info --source "build" -- "Starting parallel builds: frontend + backend"

# Send build commands to each surface
cmux send --surface surface:2 "cd packages/frontend && npm run build 2>&1\n"
cmux send --surface surface:3 "cd packages/backend && npm run build 2>&1\n"

cmux set-progress 0.3 --label "Builds running"
```

## 4. Poll for Completion

```bash
# Poll with increasing intervals
frontend_done=false
backend_done=false

for wait_time in 5 10 15 30 30; do
  sleep "$wait_time"

  if [ "$frontend_done" = false ]; then
    fe_output=$(cmux read-screen --surface surface:2 --lines 15)
    if echo "$fe_output" | grep -q "built in\|Build complete\|error\|ERROR"; then
      frontend_done=true
      if echo "$fe_output" | grep -qi "error"; then
        cmux set-status frontend "✗ Failed" --icon xmark --color "#C62828"
        cmux log --level error --source "build" -- "Frontend build failed"
      else
        cmux set-status frontend "✓ Done" --icon checkmark --color "#196F3D"
        cmux log --level success --source "build" -- "Frontend build succeeded"
      fi
    fi
  fi

  if [ "$backend_done" = false ]; then
    be_output=$(cmux read-screen --surface surface:3 --lines 15)
    if echo "$be_output" | grep -q "Successfully compiled\|Build complete\|error\|ERROR"; then
      backend_done=true
      if echo "$be_output" | grep -qi "error"; then
        cmux set-status backend "✗ Failed" --icon xmark --color "#C62828"
        cmux log --level error --source "build" -- "Backend build failed"
      else
        cmux set-status backend "✓ Done" --icon checkmark --color "#196F3D"
        cmux log --level success --source "build" -- "Backend build succeeded"
      fi
    fi
  fi

  # Update progress based on completion
  if [ "$frontend_done" = true ] && [ "$backend_done" = true ]; then
    break
  elif [ "$frontend_done" = true ] || [ "$backend_done" = true ]; then
    cmux set-progress 0.7 --label "One build complete"
  fi
done
```

## 5. Read Final Results

```bash
# Capture full output for reporting
cmux read-screen --surface surface:2 --lines 50
cmux read-screen --surface surface:3 --lines 50

# Check for build artifacts
cmux send --surface surface:2 "ls -la dist/ 2>/dev/null && echo 'ARTIFACTS_EXIST' || echo 'NO_ARTIFACTS'\n"
sleep 2
cmux read-screen --surface surface:2 --lines 5
```

## 6. Report and Clean Up

```bash
# Final status
cmux set-progress 1.0 --label "Builds complete"
cmux notify --title "Parallel Builds" --body "Frontend and backend builds finished"

# Close the build surfaces
cmux close-surface --surface surface:3
cmux close-surface --surface surface:2

# Clean up sidebar
cmux clear-progress
cmux clear-status frontend
cmux clear-status backend
```

## Sidebar Timeline

What the user sees in the sidebar during this workflow:

| Time | Progress | Status |
|------|----------|--------|
| 0s | `[▓░░░░] Starting builds` | `🔨 frontend: Building...` / `🔨 backend: Building...` |
| 5s | `[▓▓░░░] Builds running` | *(same)* |
| ~20s | `[▓▓▓▓░] One build complete` | `✓ frontend: Done` / `🔨 backend: Building...` |
| ~35s | `[▓▓▓▓▓] Builds complete` | `✓ frontend: Done` / `✓ backend: Done` |
| +2s | *(cleared)* | *(cleared)* |

## Tips

- **Use `--scrollback`** on `read-screen` if build output is long and scrolled past the visible area.
- **Use workspace tabs** instead of splits for builds that need different working directories or environments — `cmux new-workspace --name "Frontend" --command "cd packages/frontend && npm run build"`.
- **Signal-based sync** is more reliable than polling for coordinating post-build steps: end each build command with `&& cmux wait-for --signal fe-done` and block on `cmux wait-for fe-done --timeout 300`.
