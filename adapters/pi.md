# Adapter: pi

## Step 1 — install the rules

Copy `rules/AGENTS.md` to your global rules file and `rules/AGENTS-EXEC.md`
next to it:

```bash
cp rules/AGENTS.md ~/.pi/agent/AGENTS.md
cp rules/AGENTS-EXEC.md ~/.pi/agent/AGENTS-EXEC.md
```

(If you already have a `~/.pi/agent/AGENTS.md`, append instead of
overwriting — pi loads it into every session.) Where this workflow's
rules conflict with an existing rules file, this workflow's rules
win within the purview of the workflow — greenfield design work;
outside that purview the existing file stands.

## Step 2 — install the skills

Every top-level folder under `~/.agents/skills/` becomes a skill:

```bash
mkdir -p ~/.agents/skills
cp -R skills/* ~/.agents/skills/
```

The `comprehension` folder holds a persona, not a skill — pi ignores
folders without a `SKILL.md`, which is correct; grill-me's audit step
dispatches it by path.

## Step 3 — WORKFLOW.md

Put `WORKFLOW.md` somewhere durable (e.g. `~/greenfield-workflow/`) and
note its path at the bottom of your `~/.pi/agent/AGENTS.md` under "The
design contract". pi injects AGENTS.md at session start; the agent reads
WORKFLOW.md from there when design work begins.

## The /exec grant

pi's exec skill is not bundled (it depends on a machine-local router
extension) — a deliberate drop: the full three-gate protocol ships
intact in `rules/AGENTS-EXEC.md`, which every adapter installs. The
equivalent: AGENTS-EXEC.md's trigger section says the
operator grants execution with an exact command; with no router
installed, paste this one line to grant: `read ~/.pi/agent/AGENTS-EXEC.md
and run under its three-gate protocol.` Everything after that is
protocol, not permission-seeking.
