# UM EECS 498-002 Embedded AI project repo template

A downloadable design workflow for coding agents on a **semester-long MDE
project** where a team starts from a stakeholder problem. The workflow comprises the
rules, design contract, algorithmic scoping tool, and skills that together carry a
team from elevator pitch to usability-tested MVP. Pick one coding agent for the
semester (Claude with Anthropic models, Codex with ChatGPT, Antigravity with
Gemini, OpenCode or pi with open-weight models); models may change during the
semester, the agent does not.

Everything here is plain markdown and one small Python script. No installers, no
dependencies, no accounts. The repo layout is the installation.

## What you get

```
embedded/
├── README.md            ← you are here
├── HONOR-CODE-PLEDGE.md the Honor Code Pledge ((you sign this once; submit as a wiki page)
├── AGENTS.md            the agent's standing rules (your agent reads this)
├── AGENTS-EXEC.md       the permission-to-run-anything protocol
├── WORKFLOW.md          the semester contract (read, not run, by the agent)
├── tools/
    └── algorithmic_scoping.py   the scope-sizing script (runs as-is)
├── plans/               the design documents of record (see plans/README.md)   
├── .gitignore           the course ignore rules (build artifacts, caches)
├── .claude/skills       → .agents/skills (symlink, for Claude Code)
├── .opencode/skills     → .agents/skills (symlink, for OpenCode)
└── .agents/skills/      (for Antigravity, Codex, pi)
    ├── grill-me/        converge a settled design into a plan/story-map draft
    ├── comprehension/   naive-reader auditor (a EGM persona, not a command)
    ├── design-critic/   hostile risk auditor for operational proposals (EGM persona)    
    ├── review/          code review: bugs, risk, leanness, restructuring
    ├── exec/            build, test, validate    
    ├── debug/           root cause before any fix
    └── {go,py,rs,ts,kotlin,swift}-style/
```

## Install — step by step

Work in a terminal. If you have never used one: the text after `$` is
what you type, then press Enter (the "return" key). Lines not starting
with `$` are what the computer prints back.

**Step 1 — create the team repository** from the course template (see
the getting-started guide) and clone it locally. Everything the workflow
produces lives in that repository: README.md, WORKFLOW.md, and the
subfolders below.

**Step 3 — pick your harness.** Nothing to install: the repo ships
`.claude/skills` and `.opencode/skills` as symlinks to `.agents/skills/`,
which pi, Codex and Antigravity also discover natively. On Windows,
checkouts materialize symlinks as plain text files — there, run
`cp -R .agents/skills .claude/skills` (and the `.opencode/skills` variant).

If your harness is not listed: point it at the `AGENTS.md` at the repo
root (Claude Code: CLAUDE.md; Codex/OpenCode: AGENTS.md as is; others:
check the docs), and concatenate `.agents/skills/*/SKILL.md` into one
SKILLS.md the agent can be pointed at.

Where this workflow's rules conflict with an existing rules file, this
workflow's rules win within the purview of the workflow — semester
greenfield design work; outside that purview the existing file stands.

**NOTE.** The native-discovery claims are verified against each
harness's current documentation; verify against your harness's own docs
if anything misbehaves.

**Step 4 — open your project repo in your agent** and start a session.
The agent now carries the rules. Tell it: "read WORKFLOW.md and start
beat 1." The contract tells the agent how to behave for the rest of the
term: it drafts, the team chooses; it derives every table from the
interview transcripts; it never writes code before beat 9.

**Step 5 — know the commands.** Type them exactly, lowercase:

- `/grill-me` — beat 5's convergence interview: locks the settled
  scope into the technical proposal, acceptance criteria, and story
  map. (Not before — see the trap below.)
- `/review` — applies to **code**: run it after implementation, before
  build, test, and validation — before each course code drop, it returns
  a findings report you adjudicate.
- `/exec` — grants agent permission to run code: it suspends the
    write-only default and loads `AGENTS-EXEC.md`'s three-gate
    protocol; your harness's own approval prompts may still apply.
- `/debug` — applies to **code**, and only when a bug surfaces (or paste
  the error); the agent must find the root cause before fixing anything.

Granting permission to run code is deliberate: by default the agent writes code but
never runs it. When it says it needs to run something to verify, reply with an
explicit yes — or type the exact command `/exec`. The protocol it then follows is 
in `AGENTS-EXEC.md`. You may need to run two instances of your agent, one on your
laptop and another on your backend server. Your laptop may not be set up to build,
validate, test your back-end code (missing HTTPS support and SQLite db, for example)
and vice versa your server may not be set up to build, validate, text your front-end 
code (missing Xcode or Android Studio). Hence the explicit `/exec` command.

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

Prepared by Sugih Jamin | Last updated: December 20th, 2026

**Acknowledgments**: *GLM 5.3 Flash helped prepare the template. All structural concepts, technical details, and final editorial decisions remain entirely my responsibility. This work was made possible by the generous kWh support from Neuralwatt. Thank you.*
