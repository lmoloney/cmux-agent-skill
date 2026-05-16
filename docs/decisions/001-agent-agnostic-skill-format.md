---
status: accepted
date: 2026-05-16
---

# 001 — Agent-Agnostic Skill Format

## Context

The cmux skills ecosystem is currently Claude Code focused — skills live at `~/.claude/skills/SKILL.md` in a single-file format. Other agent platforms (Copilot CLI, Codex, Cursor) have different skill and instruction mechanisms. We wanted a skill that works across platforms without maintaining separate copies of the same content.

Maintaining per-platform forks would mean duplicating the core command reference, safety rules, and patterns across multiple files — with inevitable drift as cmux evolves.

## Options Considered

### 1. Claude Code only

Match the existing ecosystem. Single `SKILL.md` at `~/.claude/skills/cmux/SKILL.md`.

- **Pro:** Zero friction for Claude Code users. Matches established convention.
- **Con:** Locks out Copilot CLI, Codex, Cursor users. Contributions only come from one ecosystem.

### 2. Copilot CLI only

Ship as a Copilot CLI custom instruction / extension.

- **Pro:** Matches Luke's primary platform.
- **Con:** Same lock-in problem in reverse. Ignores the existing Claude Code skill ecosystem.

### 3. Agent-agnostic core + platform install guides

One canonical skill (`skills/cmux/SKILL.md` + reference modules) with no platform-specific content. Each platform gets an install guide in `install/` explaining how to wire the skill into that agent's instruction system.

- **Pro:** Single source of truth. Adding a platform is one install guide, not a content fork.
- **Con:** Slightly more installation steps than a single-platform skill.

## Decision

**Option 3: Agent-agnostic core with platform-specific installation guides.**

The core `SKILL.md` contains no platform-specific content — no `/cmux` slash commands, no `~/.claude/` paths, no Copilot-specific hooks. Platform-specific installation, hooks, and rules live in `install/`.

## Consequences

- Adding a new agent platform means writing one install guide — the core skill stays untouched.
- Community contributions work regardless of which agent the contributor uses.
- The skill references cmux CLI commands directly, not platform wrappers, so it stays valid as cmux evolves.
- Trade-off: users follow a two-step install (clone + copy) instead of a one-liner. Acceptable given the multi-platform benefit.
- If a platform requires fundamentally different content (not just different install paths), this decision should be revisited.
