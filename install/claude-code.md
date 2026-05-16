# cmux Agent Skill — Claude Code Installation

Four integration methods. Method 1 gives Claude the full skill; Methods 3–4
are lightweight alternatives for basic cmux awareness.

---

## Method 1: Global Skill Installation

Install the full skill so Claude can load it in any project.

```bash
# Option A: Copy the skill files
mkdir -p ~/.claude/skills/cmux-agent
cp -r /path/to/cmux-agent-skill/skills/cmux/* ~/.claude/skills/cmux-agent/

# Option B: Clone + symlink (stays up to date with git pull)
git clone https://github.com/lmoloney/cmux-agent-skill.git ~/cmux-agent-skill
mkdir -p ~/.claude/skills/cmux-agent
ln -sf ~/cmux-agent-skill/skills/cmux/SKILL.md ~/.claude/skills/cmux-agent/SKILL.md
ln -sf ~/cmux-agent-skill/skills/cmux/references ~/.claude/skills/cmux-agent/references
```

Claude can then load the skill with `/cmux` or by referencing
`~/.claude/skills/cmux-agent/SKILL.md` in conversation.

---

## Method 2: Per-Project Skill

Install the skill into a single project so it's available only in that repo.

```bash
cd /path/to/your/project
mkdir -p .claude/skills/cmux

# Copy the skill and references
cp /path/to/cmux-agent-skill/skills/cmux/SKILL.md .claude/skills/cmux/
cp -r /path/to/cmux-agent-skill/skills/cmux/references .claude/skills/cmux/
```

Add `.claude/skills/cmux/` to `.gitignore` if you don't want it committed, or
commit it to share cmux awareness with the team.

---

## Method 3: Always-On Rule

A lightweight directive (~66 tokens) that gives Claude basic cmux awareness in
every session without loading the full skill.

1. Create the rules directory if it doesn't exist:

```bash
mkdir -p ~/.claude/rules
```

2. Save the rule from [`claude-rule.md`](claude-rule.md) as `~/.claude/rules/cmux.md`:

```bash
cp /path/to/cmux-agent-skill/install/claude-rule.md ~/.claude/rules/cmux.md
```

This costs almost nothing in context and teaches Claude the essentials. For
deeper operations (browser automation, multi-agent patterns), Claude can load
the full skill on demand.

---

## Method 4: CLAUDE.md Snippet

Add cmux awareness to a specific project's `CLAUDE.md`:

1. Open (or create) `CLAUDE.md` in your project root
2. Add the following section:

````markdown
## cmux Terminal Integration

When running inside cmux (detected via `CMUX_WORKSPACE_ID` environment variable):

- **Report progress** via `cmux set-progress <0.0-1.0> --label "text"` and `cmux clear-progress` when done
- **Show status** via `cmux set-status <key> <value>` and `cmux clear-status <key>` when done
- **Notify on completion** via `cmux notify --title "Title" --body "Body"`
- **Log milestones** via `cmux log --level <info|success|warning|error> --source "claude" -- "message"`
- **Split panes** for parallel work via `cmux new-split right` then `cmux send --surface <ref> "command\n"`
- **Read output** from other surfaces via `cmux read-screen --surface <ref> --lines <n>`
- **Check orientation** via `cmux identify --json` before operating on other surfaces
- **Never send input** to surfaces you don't own — the user might be typing
- **Clean up** panes/surfaces you created when done
- When not in cmux, silently skip all cmux operations

For the full command reference, see `.claude/skills/cmux/SKILL.md` or load the `/cmux` skill.
````

3. Commit `CLAUDE.md`

---

## Which method should I use?

| Scenario | Recommended |
|----------|-------------|
| Want full cmux power in every project | **Method 1** (global skill) |
| Only need cmux in one project | **Method 2** (per-project skill) |
| Want basic awareness everywhere, low cost | **Method 3** (always-on rule) |
| Quick per-project setup, no skill files | **Method 4** (CLAUDE.md snippet) |
| Maximum coverage | **Method 1 + Method 3** combined |
