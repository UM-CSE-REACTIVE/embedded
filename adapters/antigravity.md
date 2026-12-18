# Adapter: Antigravity (Gemini)

## Step 1 — install the rules

Antigravity reads `GEMINI.md` from the workspace root:

```bash
cp rules/AGENTS.md GEMINI.md
cp rules/AGENTS-EXEC.md GEMINI-EXEC.md   # referenced from GEMINI.md
```

If GEMINI.md exists, append under a `## Design contract` heading.
Where this workflow's rules conflict with an existing rules file, this
workflow's rules win within the purview of the workflow — greenfield
design work; outside that purview the existing file stands.

## Step 2 — install the skills

No skills directory: flatten as with Codex.

```bash
cat skills/*/SKILL.md skills/comprehension/persona.md > SKILLS.md
```

Antigravity's own subagent machinery can dispatch the comprehension
persona by path when grill-me's audit step asks for it; if your version
lacks subagents, open a second chat window, paste the persona file plus
the draft path, and copy the report back.

## Step 3 — WORKFLOW.md

Keep `WORKFLOW.md` at the workspace root; GEMINI.md points the agent at
it.

## The /exec grant

No slash commands: the agent asks for an explicit grant, you reply yes
in chat. AGENTS-EXEC.md governs everything after.
