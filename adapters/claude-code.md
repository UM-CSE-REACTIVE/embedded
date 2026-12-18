# Adapter: Claude Code

## Step 1 — install the rules

Claude Code reads `CLAUDE.md` from the project root (or `~/.claude/CLAUDE.md`
for every project):

```bash
cp rules/AGENTS.md CLAUDE.md
cp rules/AGENTS-EXEC.md CLAUDE-EXEC.md   # referenced from CLAUDE.md
```

If CLAUDE.md already exists, append the rules file to it under a
`## Design contract` heading.
Where this workflow's rules conflict with an existing rules file, this
workflow's rules win within the purview of the workflow — greenfield
design work; outside that purview the existing file stands.

Claude Code ≥2.1.277 also reads AGENTS.md natively (when no CLAUDE.md
exists in the path); the CLAUDE.md install above is kept as the
explicit, always-loaded choice.

## Step 2 — install the skills

Claude Code discovers skills under `.claude/skills/<name>/SKILL.md`:

```bash
mkdir -p .claude/skills
for d in skills/*/; do
  [ -f "$d/SKILL.md" ] && cp -R "$d" ".claude/skills/$(basename "$d")"
done
cp skills/comprehension/persona.md .claude/skills/comprehension-persona.md
```

The comprehension persona has no SKILL.md by design (it is dispatched as
a subagent prompt, not invoked as a slash command); grill-me's audit step
names its path.

## Step 3 — WORKFLOW.md

Keep `WORKFLOW.md` at the project root (next to CLAUDE.md) — Claude Code
does not auto-load it; the rules file's "design contract" section tells
the agent to read it before designing.

## The /exec grant

Claude Code has no exec-router. Its trigger convention: the agent must
ask "grant execution under CLAUDE-EXEC.md?" and may only run anything
after your explicit yes in chat. If you want a typed command, add a
custom slash command `.claude/commands/exec.md` containing: `Read
CLAUDE-EXEC.md and run under its three-gate protocol.`
