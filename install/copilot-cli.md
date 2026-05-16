# cmux Agent Skill — Copilot CLI / Clawpilot Installation

Three integration methods, from lightest to richest. Pick one (or combine).

---

## Method 1: Per-Repo Custom Instruction (Recommended)

Add the snippet below to any project's `.github/copilot-instructions.md`.
Every Copilot CLI session in that repo will pick it up automatically.

1. Open (or create) `.github/copilot-instructions.md` in your project root
2. Paste the snippet from [`copilot-custom-instruction.md`](copilot-custom-instruction.md)
3. Commit and push

That's it. The agent will detect cmux via `CMUX_WORKSPACE_ID` and use the
sidebar, split panes, and notifications when available — silently skipping
everything when running outside cmux.

For the full command reference, point the agent at the skill file:

```
skills/cmux/SKILL.md            # full skill with all modules
skills/cmux/references/          # core, terminal, sidebar, browser, patterns
```

---

## Method 2: Global Custom Instruction

Same snippet, applied to *every* Copilot CLI session regardless of repo.

1. Create or edit `~/.github/copilot-instructions.md`
2. Paste the snippet from [`copilot-custom-instruction.md`](copilot-custom-instruction.md)

> **Note:** Copilot CLI reads `~/.github/copilot-instructions.md` as a global
> custom instruction file. If you already have content there, append the cmux
> section at the end.

---

## Method 3: Enhanced Hooks

Hooks fire automatically on agent lifecycle events — no custom instruction
needed. Good for notifications and status even without teaching the agent
the full cmux API.

### Basic hooks (notifications only)

Edit `~/.config/github-copilot/config.json` (or your Copilot CLI config):

```json
{
  "hooks": {
    "notification": [
      {
        "type": "command",
        "bash": "if command -v cmux &>/dev/null; then cmux notify --title 'Copilot CLI' --body 'Waiting for input'; fi",
        "timeoutSec": 5
      }
    ],
    "agentStop": [
      {
        "type": "command",
        "bash": "if command -v cmux &>/dev/null; then cmux notify --title 'Copilot CLI' --body 'Done'; fi",
        "timeoutSec": 5
      }
    ]
  }
}
```

### Enhanced hooks (notifications + sidebar status + progress cleanup)

```json
{
  "hooks": {
    "notification": [
      {
        "type": "command",
        "bash": "if command -v cmux &>/dev/null; then cmux notify --title 'Copilot CLI' --body 'Waiting for input' && cmux set-status copilot_cli 'Waiting for input' --icon bubble.left --color '#FF9500'; fi",
        "timeoutSec": 5
      }
    ],
    "agentStop": [
      {
        "type": "command",
        "bash": "if command -v cmux &>/dev/null; then cmux notify --title 'Copilot CLI' --body 'Done' && cmux clear-status copilot_cli && cmux clear-progress; fi",
        "timeoutSec": 5
      }
    ]
  }
}
```

The enhanced version:
- Sets a sidebar status entry with an icon when the agent is waiting for input
- Clears status and progress bar when the agent stops
- Still sends desktop notifications for both events

### Combining hooks with custom instructions

Hooks and custom instructions are complementary:
- **Hooks** handle lifecycle events (agent waiting, agent done) automatically
- **Custom instructions** teach the agent to use cmux *during* work (progress reporting, split panes, parallel tasks)

For the best experience, use **Method 1 + enhanced hooks**.
