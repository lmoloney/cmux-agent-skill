# Progress Tracking with Markdown Viewer

Use the markdown viewer and sidebar together for real-time, visible progress during a multi-step task.

**Scenario:** Setting up a new TypeScript project — initialising the repo, installing dependencies, configuring linting, creating the project structure, and running initial tests. The user can watch progress in the markdown viewer while status updates appear in the sidebar.

## 1. Create the Task Plan

```bash
# Create a progress file in the project directory
cat > task-progress.md << 'PLAN'
# Project Setup Progress

## Steps

- [ ] Initialise repository and package.json
- [ ] Install dependencies (TypeScript, ESLint, Vitest)
- [ ] Configure TypeScript (tsconfig.json)
- [ ] Configure ESLint
- [ ] Create project structure (src/, tests/)
- [ ] Write initial source files
- [ ] Write smoke tests
- [ ] Run tests and verify

## Status

⏳ Starting...

## Log

| Time | Event |
|------|-------|
PLAN
```

## 2. Open the Markdown Viewer

```bash
# Split and open the live-reloading viewer
cmux new-split right
cmux markdown open task-progress.md

# Set initial sidebar state
cmux set-progress 0.0 --label "Project setup"
cmux set-status setup "Initialising" --icon gear
cmux log --level info --source "setup" -- "Starting new TypeScript project setup"
```

Layout:

```
┌─────────────────┬─────────────────┐
│  surface:1      │ surface:2       │
│  (agent)        │ Markdown Viewer │
│                 │ (live-reload)   │
└─────────────────┴─────────────────┘
```

The markdown viewer watches the file for changes and refreshes automatically.

## 3. Work Through Steps

Each step: do the work, check the box, update the status line, and append to the log. The viewer updates in real time.

### Step 1: Initialise repository

```bash
# Do the work
git init && npm init -y

# Update progress file — check the box
sed -i '' 's/- \[ \] Initialise repository/- [x] Initialise repository/' task-progress.md

# Append to log table
echo "| $(date +%H:%M:%S) | ✓ Repository initialised |" >> task-progress.md

# Update status line
sed -i '' 's/⏳ Starting.../🔧 Installing dependencies.../' task-progress.md

# Update sidebar
cmux set-progress 0.125 --label "1/8 — Repo init"
cmux set-status setup "Installing deps" --icon hammer
```

### Step 2: Install dependencies

```bash
npm install --save-dev typescript eslint vitest @types/node

sed -i '' 's/- \[ \] Install dependencies/- [x] Install dependencies/' task-progress.md
echo "| $(date +%H:%M:%S) | ✓ Dependencies installed (typescript, eslint, vitest) |" >> task-progress.md
sed -i '' 's/🔧 Installing dependencies.../🔧 Configuring TypeScript.../' task-progress.md

cmux set-progress 0.25 --label "2/8 — Deps installed"
cmux set-status setup "Configuring TS" --icon doc
```

### Step 3: Configure TypeScript

```bash
cat > tsconfig.json << 'EOF'
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "outDir": "dist",
    "rootDir": "src",
    "strict": true,
    "declaration": true
  },
  "include": ["src/**/*"]
}
EOF

sed -i '' 's/- \[ \] Configure TypeScript/- [x] Configure TypeScript/' task-progress.md
echo "| $(date +%H:%M:%S) | ✓ tsconfig.json created (strict, ES2022, NodeNext) |" >> task-progress.md
sed -i '' 's/🔧 Configuring TypeScript.../🔧 Configuring ESLint.../' task-progress.md

cmux set-progress 0.375 --label "3/8 — TS configured"
cmux set-status setup "Configuring lint" --icon doc
```

### Step 4: Configure ESLint

```bash
cat > eslint.config.js << 'EOF'
import eslint from "@eslint/js";
export default [eslint.configs.recommended];
EOF

sed -i '' 's/- \[ \] Configure ESLint/- [x] Configure ESLint/' task-progress.md
echo "| $(date +%H:%M:%S) | ✓ ESLint configured (flat config) |" >> task-progress.md
sed -i '' 's/🔧 Configuring ESLint.../🔧 Creating project structure.../' task-progress.md

cmux set-progress 0.5 --label "4/8 — Lint configured"
cmux set-status setup "Creating structure" --icon folder
```

### Step 5: Create project structure

```bash
mkdir -p src tests

sed -i '' 's/- \[ \] Create project structure/- [x] Create project structure/' task-progress.md
echo "| $(date +%H:%M:%S) | ✓ Created src/ and tests/ |" >> task-progress.md
sed -i '' 's/🔧 Creating project structure.../🔧 Writing source files.../' task-progress.md

cmux set-progress 0.625 --label "5/8 — Structure created"
cmux set-status setup "Writing source" --icon doc
```

### Step 6: Write initial source files

```bash
cat > src/index.ts << 'EOF'
export function greet(name: string): string {
  return `Hello, ${name}!`;
}
EOF

sed -i '' 's/- \[ \] Write initial source/- [x] Write initial source/' task-progress.md
echo "| $(date +%H:%M:%S) | ✓ src/index.ts created |" >> task-progress.md
sed -i '' 's/🔧 Writing source files.../🔧 Writing tests.../' task-progress.md

cmux set-progress 0.75 --label "6/8 — Source written"
cmux set-status setup "Writing tests" --icon doc
```

### Step 7: Write smoke tests

```bash
cat > tests/index.test.ts << 'EOF'
import { describe, it, expect } from "vitest";
import { greet } from "../src/index.js";

describe("greet", () => {
  it("returns greeting with name", () => {
    expect(greet("World")).toBe("Hello, World!");
  });

  it("handles empty string", () => {
    expect(greet("")).toBe("Hello, !");
  });
});
EOF

sed -i '' 's/- \[ \] Write smoke tests/- [x] Write smoke tests/' task-progress.md
echo "| $(date +%H:%M:%S) | ✓ tests/index.test.ts created (2 test cases) |" >> task-progress.md
sed -i '' 's/🔧 Writing tests.../🔧 Running tests.../' task-progress.md

cmux set-progress 0.875 --label "7/8 — Tests written"
cmux set-status setup "Running tests" --icon hammer
```

### Step 8: Run tests

```bash
npx vitest run

sed -i '' 's/- \[ \] Run tests and verify/- [x] Run tests and verify/' task-progress.md
echo "| $(date +%H:%M:%S) | ✓ All tests passed |" >> task-progress.md
sed -i '' 's/🔧 Running tests.../✅ Setup complete!/' task-progress.md

cmux set-progress 1.0 --label "8/8 — All done"
cmux set-status setup "✓ Complete" --icon checkmark --color "#196F3D"
cmux log --level success --source "setup" -- "Project setup complete: 2 tests passing"
```

## 4. Final State in Markdown Viewer

The user sees this in the markdown viewer (auto-refreshed):

```markdown
# Project Setup Progress

## Steps

- [x] Initialise repository and package.json
- [x] Install dependencies (TypeScript, ESLint, Vitest)
- [x] Configure TypeScript (tsconfig.json)
- [x] Configure ESLint
- [x] Create project structure (src/, tests/)
- [x] Write initial source files
- [x] Write smoke tests
- [x] Run tests and verify

## Status

✅ Setup complete!

## Log

| Time | Event |
|------|-------|
| 14:30:01 | ✓ Repository initialised |
| 14:30:08 | ✓ Dependencies installed (typescript, eslint, vitest) |
| 14:30:09 | ✓ tsconfig.json created (strict, ES2022, NodeNext) |
| 14:30:09 | ✓ ESLint configured (flat config) |
| 14:30:09 | ✓ Created src/ and tests/ |
| 14:30:10 | ✓ src/index.ts created |
| 14:30:10 | ✓ tests/index.test.ts created (2 test cases) |
| 14:30:14 | ✓ All tests passed |
```

## 5. Notify and Clean Up

```bash
# Desktop notification
cmux notify --title "Project Setup" --body "TypeScript project ready — 2 tests passing"

# Clean up sidebar
cmux clear-progress
cmux clear-status setup

# Optionally close the markdown viewer
cmux close-surface --surface surface:2

# Clean up the progress file (it's served its purpose)
rm task-progress.md
```

## Tips

- **The viewer auto-refreshes** on file changes — no need to close and reopen it.
- **Use `sed -i ''` on macOS** (BSD sed) or `sed -i` on Linux for in-place edits.
- **Combine sidebar + viewer** — the sidebar shows quick status at a glance; the viewer shows detailed progress with logs. They complement each other.
- **For error handling**, update the status line to show the failure and add a red log entry. Don't silently continue — the user is watching the viewer.
- **Keep the progress file in the project directory** rather than `/tmp` so it's visible in the file tree too.
- **For longer tasks**, add a timing column to track how long each step took.
