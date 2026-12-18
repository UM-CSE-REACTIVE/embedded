# Adapter: OpenCode

## Step 1 — install the rules

OpenCode reads `AGENTS.md` from the project root (or the global rules
file `~/.config/opencode/AGENTS.md`):

```bash
cp rules/AGENTS.md AGENTS.md
cp rules/AGENTS-EXEC.md AGENTS-EXEC.md   # referenced from AGENTS.md
```

If AGENTS.md exists, append under a `## Design contract` heading.
When AGENTS.md is installed globally, AGENTS-EXEC.md stays
project-side and the global file points to the project copy.
Where this workflow's rules conflict with an existing rules file, this
workflow's rules win within the purview of the workflow — greenfield
design work; outside that purview the existing file stands.

## Step 2 — install the skills

No skills directory: flatten as with Codex.

```bash
cat skills/*/SKILL.md skills/comprehension/persona.md > SKILLS.md
```

OpenCode's subagent support (where present) dispatches the comprehension
persona by pasting the persona file into the subagent's prompt.

## Step 3 — WORKFLOW.md

Keep `WORKFLOW.md` at the project root; AGENTS.md points the agent at
it.

## The /exec grant

No slash-command mechanism: the agent asks for an explicit grant, you
reply yes in chat. AGENTS-EXEC.md governs everything after.
