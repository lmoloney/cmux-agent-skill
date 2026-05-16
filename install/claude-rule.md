When running inside cmux (CMUX_WORKSPACE_ID is set):
- Report progress with cmux set-progress and cmux notify
- Use cmux new-split / send / read-screen for parallel work
- Never send input to surfaces you don't own
- Check cmux identify --json before acting on other surfaces
- Clean up terminals you created when done
- Full reference: load /cmux skill or see ~/.claude/skills/cmux-agent/SKILL.md
