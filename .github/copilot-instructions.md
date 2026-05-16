# cmux Agent Skill — Copilot Instructions

## What this repo is

A multi-platform AI agent skill for [cmux](https://cmux.com), the macOS terminal built for AI coding agents. The skill teaches agents (Copilot CLI, Claude Code, etc.) how to drive cmux's CLI for terminal orchestration, browser automation, progress reporting, and multi-agent workflows.

## Project structure

```
cmux-agent-skill/
├── skills/cmux/             ← agent-agnostic skill (SKILL.md + reference modules)
├── install/                 ← platform-specific installation guides
├── agents/                  ← agent definitions (Copilot CLI)
├── examples/                ← usage examples
└── docs/decisions/          ← ADRs
```

## Build / test / lint

No build step — this is a documentation/skill project. Validation:

```bash
# Verify all cmux commands referenced in SKILL.md exist
cmux --help 2>&1 | grep -c "Available commands"

# Check markdown formatting
npx markdownlint-cli2 "**/*.md"
```

## Key conventions

- **Agent-agnostic SKILL.md** — the core skill content works across agent platforms. Platform-specific bits go in `install/`.
- **Modular references** — each capability area (terminal, sidebar, browser, patterns) has its own reference doc in `skills/cmux/references/`.
- **Verified against cmux CLI** — all commands must be verified against `cmux --help` before inclusion. Currently verified against v0.63.2.
- **Safety-first** — the skill includes explicit safety rules (don't send input to user-owned surfaces, check context before acting, clean up created resources).

## Writing style

- Terse, command-focused. Show the command, then one line explaining when to use it.
- Use bash code blocks for all commands.
- Short refs (`workspace:1`, `pane:2`, `surface:3`) in examples, never UUIDs.
- Group related commands under clear headings.
