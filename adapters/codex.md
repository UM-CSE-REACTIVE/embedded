# Adapter: Codex (ChatGPT CLI / IDE extension)

## Step 1 — install the rules

Codex reads `AGENTS.md` from the project root (or `~/.codex/AGENTS.md`
globally):

```bash
cp rules/AGENTS.md AGENTS.md
cp rules/AGENTS-EXEC.md AGENTS-EXEC.md   # referenced from AGENTS.md
```

If AGENTS.md already exists, append under a `## Design contract` heading.
Where this workflow's rules conflict with an existing rules file, this
workflow's rules win within the purview of the workflow — greenfield
design work; outside that purview the existing file stands.

## Step 2 — install the skills

Codex has no skills directory. Flatten the skills into one reference
document the agent reads on demand:

```bash
cat skills/*/SKILL.md skills/comprehension/persona.md > SKILLS.md
```

AGENTS.md's "style skills" and "review before shipping" sections name
the files; with the flattened document, tell the agent once per session:
"style and review procedures are in SKILLS.md — read the relevant section
before writing or reviewing code." (Or paste SKILLS.md into AGENTS.md if
your context budget allows — the whole bundle is ~25 KB.)

## Step 3 — WORKFLOW.md

Keep `WORKFLOW.md` at the project root; AGENTS.md's "design contract"
section points the agent at it.

## The /exec grant

Codex has built-in approval modes for its own sandbox, but no custom
slash commands: the agent must ask for an explicit grant before any
run, and you reply yes in chat. AGENTS-EXEC.md's protocol governs
everything after the yes.
