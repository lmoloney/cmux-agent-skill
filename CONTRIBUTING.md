# Contributing to cmux-agent-skill

Thanks for your interest in contributing! This project provides AI agent skills for the cmux terminal.

## How to contribute

1. Fork the repo
2. Create a feature branch (`git checkout -b feature/my-change`)
3. Make your changes
4. Verify commands against `cmux --help` (current target: v0.63.2)
5. Submit a PR

## What we're looking for

- **New workflow patterns** — if you've found a useful cmux + agent pattern, add it to `skills/cmux/references/patterns.md`
- **Platform support** — installation guides for additional agent platforms (Codex, Cursor, etc.)
- **Command updates** — when cmux releases new commands, update the relevant reference docs
- **Bug fixes** — incorrect commands, broken examples, unclear instructions

## Guidelines

- All cmux commands must be verified against `cmux --help` before inclusion
- Keep the SKILL.md agent-agnostic — platform-specific content goes in `install/`
- Use short refs (`workspace:1`, not UUIDs) in examples
- Include safety rules for any pattern that could disrupt the user's workflow

## Reporting issues

Open an issue with:
- Your cmux version (`cmux version`)
- Your agent platform (Copilot CLI, Claude Code, etc.)
- What you expected vs what happened
