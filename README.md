# cmux-agent-skill

AI agent skill for [cmux](https://cmux.com) — the macOS terminal built for coding agents.

Teaches AI agents to drive cmux for terminal orchestration, progress reporting, browser automation, and multi-agent workflows. Works with **Copilot CLI**, **Claude Code**, and other agent platforms.

## Features

| Feature | Description |
|---------|-------------|
| Terminal Control | Split panes, create workspaces, send commands, read output |
| Progress Reporting | Sidebar progress bars, status entries, log messages, notifications |
| Browser Automation | Built-in WebKit browser with snapshot/refs (no CSS selector guessing) |
| Markdown Viewer | Live-reloading preview for task progress tracking |
| Multi-Agent Patterns | Fan-out, polling, signal-based sync, subagent orchestration |

## Quick Install

### Copilot CLI / Clawpilot

Add the following to your repo's `.github/copilot-instructions.md`:

```markdown
## cmux Terminal Skill

When running inside cmux (detected via `$CMUX_WORKSPACE_ID`), read and follow
the skill file at one of these locations:

- `~/.copilot/skills/cmux/SKILL.md` (user-level install)
- `<repo>/.github/skills/cmux/SKILL.md` (repo-level install)

The skill teaches you terminal orchestration, sidebar progress reporting,
browser automation, and multi-agent patterns. Reference modules are in the
`references/` subdirectory next to the skill file.

Always check `$CMUX_WORKSPACE_ID` before attempting any `cmux` commands.
If unset, fall back to standard terminal behaviour.
```

Then copy the skill files:

```bash
mkdir -p ~/.copilot/skills/cmux
git clone https://github.com/lmoloney/cmux-agent-skill.git /tmp/cmux-agent-skill
cp -r /tmp/cmux-agent-skill/skills/cmux/* ~/.copilot/skills/cmux/
rm -rf /tmp/cmux-agent-skill
```

### Claude Code

```bash
mkdir -p ~/.claude/skills/cmux-agent
git clone https://github.com/lmoloney/cmux-agent-skill.git /tmp/cmux-agent-skill
cp -r /tmp/cmux-agent-skill/skills/cmux/* ~/.claude/skills/cmux-agent/
rm -rf /tmp/cmux-agent-skill
```

## Skill Modules

The core skill is [`skills/cmux/SKILL.md`](skills/cmux/SKILL.md). Detailed reference docs live in `skills/cmux/references/`:

| Module | Description |
|--------|-------------|
| [terminal.md](skills/cmux/references/terminal.md) | Workspaces, panes, sending commands, reading output |
| [sidebar.md](skills/cmux/references/sidebar.md) | Progress bars, status entries, log messages, notifications |
| [browser.md](skills/cmux/references/browser.md) | WebKit browser control, snapshots, element refs, actions |
| [patterns.md](skills/cmux/references/patterns.md) | Multi-agent orchestration, fan-out, polling, signals |
| [core.md](skills/cmux/references/core.md) | Detection, safety rules, quick orientation |

## Examples

| Example | Description |
|---------|-------------|
| [parallel-test-runner](examples/parallel-test-runner.md) | Fan-out test suites across panes with progress reporting |
| [browser-login-flow](examples/browser-login-flow.md) | Automate a web login using snapshot refs |
| [multi-agent-build](examples/multi-agent-build.md) | Coordinate build + lint + test agents with signal-based sync |

## Requirements

- macOS 14.0+
- cmux installed:
  ```bash
  brew tap manaflow-ai/cmux && brew install --cask cmux
  ```
- Running inside a cmux terminal (`$CMUX_WORKSPACE_ID` must be set)

## Verified Against

cmux CLI **v0.63.2**

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
