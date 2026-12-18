# UM EECS 498-002 Embedded AI project repo template

A downloadable design workflow for coding agents on a **semester-long MDE
project** where a team starts from a stakeholder problem. The workflow comprises the
rules, design contract, algorithmic scoping tool, and skills that together carry a
team from elevator pitch to usability-tested MVP. You can use any coding agent and
model of your choice (Claude with Anthropic models, Codex with ChatGPT, Antigravity
with Gemini, OpenCode or pi with open-weight models, etc.).

Everything here is plain markdown and one small Python script. No installers, no
dependencies, no accounts. Copying files is the whole installation.

## What you get

```
greenfield-workflow/
├── README.md            ← you are here
├── WORKFLOW.md          the semester contract (read, not run, by the agent)
├── rules/
│   ├── AGENTS.md        the agent's standing rules (install this)
│   └── AGENTS-EXEC.md   the permission-to-run-anything protocol
├── adapters/            one file per harness: exactly where to copy things
│   ├── antigravity.md, claude-code.md, 
│   ├── codex.md, opencode.md, pi.md
├── tools/
│   └── algorithmic_scoping.py   the scope-sizing script (runs as-is)
└── skills/
    ├── grill-me/        converge a settled design into a plan/story-map draft
    ├── debug/           root cause before any fix
    ├── review/          review a change: bugs, risk, leanness, restructuring
    ├── comprehension/   naive-reader auditor (a persona, not a command)
    ├── design-critic/   hostile risk auditor for operational proposals (persona)
    └── {go,py,rs,ts,kotlin,swift}-style/
```

## Install — step by step

Work in a terminal. If you have never used one: the text after `$` is
what you type, then press Enter (the "return" key). Lines not starting
with `$` are what the computer prints back.

**Step 1 — get the package onto your machine.** Unzip (or clone) the
package wherever you keep class files, e.g. your home folder. You should
now have a folder named `greenfield-workflow` containing README.md,
WORKFLOW.md, and four subfolders.

**Step 2 — create the team repository** for the project (GitHub, per
your course's repo conventions) and clone it locally. Everything the
workflow produces lives in that repository.

**Step 3 — pick your harness.** Open exactly one file from `adapters/`
matching the agent your team uses (pi, Claude Code, Codex, Antigravity,
or OpenCode). It has three numbered steps. Do those three steps. That
is the entire installation: rules → skills → note WORKFLOW.md's path.

If your harness is not listed: copy `rules/AGENTS.md` into whatever
file your harness documents as its "rules" or "instructions" file
(Claude Code: CLAUDE.md; Codex/OpenCode: AGENTS.md; others: check the
docs), and concatenate `skills/*/SKILL.md` into one SKILLS.md the agent
can be pointed at.

Where this workflow's rules conflict with an existing rules file, this
workflow's rules win within the purview of the workflow — semester
greenfield design work; outside that purview the existing file stands.

**DISCLAIMER.** The adapters are unvalidated suggestions, provided
as-is and used at your own risk; treat them as templates and let the
coding agent that will implement this workflow verify each step
against its own documentation.

**Step 4 — open your project repo in your agent** and start a session.
The agent now carries the rules. Tell it: "read WORKFLOW.md and start
beat 1." The contract tells the agent how to behave for the rest of the
term: it drafts, the team chooses; it derives every table from the
interview transcripts; it never writes code before beat 9.

**Step 5 — know the commands.** Type them exactly, lowercase:

- `/grill-me` — beat 5's convergence interview: locks the settled
  scope into the technical proposal, acceptance criteria, and story
  map. (Not before — see the trap below.)
- `/review` — before each course code drop, to get a findings report.
- `/debug` (or just paste an error) — when something breaks; the agent
  must find the root cause before fixing anything.

Granting permission to run code is deliberate: by default the agent writes code but
never runs it. When it says it needs to run something to verify, reply with an
explicit yes (or your adapter's grant command). The protocol it then follows is in
`rules/AGENTS-EXEC.md`, which every adapter installs.

**Step 6 — run the scoping script yourself** at beat 4. It is plain
Python 3; no packages to install:

```bash
python3 tools/algorithmic_scoping.py
```

Edit the `TARGET_CAPACITY` at the top (3 for bare-metal stacks, 5 for
high-level ones like Firebase or an ORM), paste in the dictionary the
agent gives you, and run. It prints your three-option Mandated Menu and
the stretch-goal expansions. The team picks from the menu.

## The two traps

**Do not open the project with `/grill-me`.** That command is beat 5,
not beat 1: it interviews the team to lock in decisions — and there is
nothing to lock in until the interviews happened, the pain-point tables
exist, the scoping script ran, and the team picked a scope. The beats
run in order: Declare → Explore I (interviews) → Generate → Scope →
Converge → Board → UIUX → Explore II (usability) → Build. Both course
drops — Skeletal Product and MVP — come after the usability study, so
no code is graded before the design has survived testing.

**Do not let the agent invent a pain point.** Every row of the §3
tables must name the interviewees who voiced it. An unsourced
requirement is the one defect this whole workflow exists to prevent —
it is what the course's grading and the viva are built to catch.

## When this workflow does NOT fit

This is the greenfield package: nothing exists yet, and the design
space lives in stakeholder interviews. If your project extends an
**existing** codebase, this contract is the wrong shape — an interview
questionnaire cannot substitute for reading the code.

<hr>

Prepared by Sugih Jamin | Last updated: December 18th, 2026

**Acknowledgments**: *GLM 5.3 Flash helped prepare the template. All structural concepts, technical details, and final editorial decisions remain entirely my responsibility. This work was made possible by the generous kWh support from Neuralwatt. Thank you.*
