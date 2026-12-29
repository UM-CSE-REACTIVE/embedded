# UM EECS 498-002 Embedded AI project repo template

A downloadable design workflow for coding agents on a **semester-long MDE project**
where a team starts from a stakeholder problem. The workflow comprises the rules,
design contract, algorithmic scoping tool, and skills that together carry a team from
elevator pitch to usability-tested MVP.

We assume you have created your team repository from this course template following
the [getting-started
guide](https://embedded.eecs.umich.edu/mde/getting-started-github-mde) and cloned your
repo locally. Everything the workflow produces lives in this repository.

## What ships in the template

```
embedded/
├── README.md            ← you are here
├── HONOR-CODE-PLEDGE.md the Honor Code Pledge (you sign this once; submit as a wiki page)
├── AGENTS.md            the agent's standing rules (your agent reads this)
├── WORKFLOW.md          the semester contract (you read, agent enforced)
├── tools/
    └── algorithmic_scoping.py   the scope-sizing script (runs as-is)
├── plans/               the design documents of record (see plans/README.md)   
├── .gitignore           the course ignore rules (build artifacts, caches)
├── .claude/skills       → .agents/skills (symlink, for Claude Code)
├── .opencode/skills     → .agents/skills (symlink, for OpenCode)
├── .agents/README.md    inventory of what else ships in .agents/
└── .agents/skills/      (for Antigravity, Codex, pi)
    ├── grill/           converge a settled design into a plan draft
    ├── coach/           viva-prep tutor: explain, dissect, quiz (HOWTO-COACH.md)
    ├── review/          code review: bugs, risk, leanness, restructuring
    ├── exec/            build, test, validate
    ├── coach/           viva-prep tutor: explain, dissect, quiz (HOWTO-COACH.md)
    └── debug/           root cause before any fix
```

## Installation

Models may change during a project, but you may find it simpler to pick *one* coding
agent for the semester (Claude with Anthropic models, Codex with ChatGPT, Antigravity
with Gemini, OpenCode or pi with open-weight models).

**Step 1 — pick your harness.** The repo ships `.claude/skills` and
`.opencode/skills` as symlinks to `.agents/skills/`, which pi, Codex and Antigravity
also discover natively. On Windows, if your cloned repo does not live completely
inside WSL, the symlinks may become plain text files; in which case, you'd need to
run `cp -R .agents/skills .claude/skills` (or the `.opencode/skills` variant).

If your harness is not listed: point it at the `AGENTS.md` at the repo root and
concatenate `.agents/skills/*/SKILL.md` into one `SKILLS.md` the agent can be pointed
at.

Where this workflow's rules conflict with an existing rules file, this workflow's
rules win within the purview of the workflow: the semester-long greenfield project
design and implementation; outside that purview the existing file stands.

**NOTE.** The `skills/` folder setups are verified against each harness's current
documentation; verify against your harness's own docs if anything misbehaves.

**Step 2 — open your project repo in your agent** and start a session. The agent now
carries the rules. Tell it: "read `WORKFLOW.md` and start beat 1." The contract tells
the agent how to behave for the rest of the term: it drafts, the team chooses; it
derives every table from the interview transcripts; it never writes code before beat
9. You are also **required** to read `WORKFLOW.md` also to familiarize yourself with
the cadence of the workflow.

**Step 3 — know the commands.** Type them exactly, lowercase:

- `/grill` — convergence: locks the settled scope into the technical proposal,
  acceptance criteria, and story map (**not** before — see the *trap* below).
- `/review` — applies to *code*: run it after implementation, before build, test, and
  validation — before each code drop, it returns a findings report you adjudicate.
- `/exec` — grants agent permission to build and run *code*: it suspends the
  write-only default and loads the three-gate protocol; your harness's own approval
  prompts may still apply.
- `/debug` — applies to *code*, and only when a bug surfaces; the agent must find the
  root cause before fixing anything.
- `/coach` — optional viva-prep tutor (see `HOWTO-COACH.md`): dissects a file you
  wrote, teaches a topic, or quizzes you on your recent commits with skeptical
  grading. Never auto-invoked; nothing it produces is graded.

Granting permission to run code is deliberate: by default the agent writes code but
never runs it. When it says it needs to run something to verify, reply with an
explicit *yes* — or type the exact command `/exec`. The protocol it then follows is
the repo's verified-execution protocol, documented in `AGENTS-EXEC.md`. You
may need to clone your repo twice and run two instances of your agent, one on your
laptop and another on your backend server. Your laptop may not be set up to build,
validate, test your back-end code (missing HTTPS support and SQLite db, for example)
and vice versa your server may not be set up to build, validate, and test your
front-end code (missing Xcode or Android Studio). Hence the explicit `/exec` command.

**Step 4 — run the scoping script yourself** at beat 4. It is plain Python 3; no
packages to install:

```bash
laptop% python3 tools/algorithmic_scoping.py 
```

Edit the `TARGET_CAPACITY` at the top (3 for bare-metal stacks, 5 for high-level ones
like Firebase or an ORM), paste in the dictionary the agent gives you, and run. It
prints your three-option Mandated Menu and the stretch-goal expansions. The team
picks from the menu.

## The two traps

**Do not open the project with `/grill`.** That command *completes* the design
process, not to start it: it consults you to lock in design decisions---there is
nothing to lock in until the stakeholder interviews happened, the pain-point tables
exist, the scoping script ran, and the team picked a scope. The beats run in order:
`Declare → Explore I (interviews) → Generate → Scope → Converge → Board → UIUX →
Explore II (usability) → Build`. Both code drops — Skeletal Product and MVP — come
after the usability study, so no code is graded before the design has survived
testing.

**Do not let the agent invent a pain point.** Every row of the §3 tables must name
the interviewees who voiced it. An unsourced requirement is the one defect this whole
workflow exists to prevent — it is what the course's grading and the viva are built
to catch.

## Keeping current with the course

The course staff may update this repo during the semester (skill fixes, rule
updates). Pick them up from `main` and merge them into your assignment branch:

```bash
$ git checkout main
$ git pull
$ git checkout llmPlay
$ git merge main
```

<hr>

Prepared by Sugih Jamin — credits and acknowledgements:
[CREDITS.md](CREDITS.md).
