# WORKFLOW.md — the greenfield design contract

This workflow governs a **semester-long greenfield project**: a mobile app built from
a stakeholder problem, not from an existing codebase. It is an adaptation and
simplification of the full Elephant-Goldfish pipeline. It incorporates stakeholder
interviews, project scoping to produce a story map, usability testing, and a
two-stage prototyping: Skeletal Product and MVP.

This worflow is for a greenfield project where nothing exists yet, where the design
space incubates in and emerges from stakeholder interviews. For projects that extend
an **existing** codebase, such as 498-008's ULCS projects, this contract is the wrong
shape — an interview questionnaire cannot substitute for reading the code. Do not use
this workflow for brownfield projects, consider the [brownfield workflow](https://github.com/UM-CSE-REACTIVE/agentic) instead.

## Roles: who is the source of what

* **Stakeholders are the fact source.** Pain points come from interview
  transcripts, never from imagination. Every row of every table names
  how many interviewees voiced it.
* **The students are the choice source.** The agent outlines; the
  students flesh out and decide. The agent never decides the scope,
  the base pick, or the design direction: it presents artifacts and
  the team chooses.
* **The agent is the artifact factory.** Every document, table,
  diagram, questionnaire draft, and critique is the agent's job. The
  students' work is interviews, choices, and the viva, the course's
  oral examination they must be able to pass.

This contract binds both parties to the division of labor. The coding agent follows
it as its rules, and the students follows it as their process. **The operator in this
document is you, the student.**

## The design documents

The design document is eleven section files in `plans/`, one per
section below, built section by section across the beats, the
workflow's phases, never one-shot, never a single megafile. **These
artifacts are what the assignments grade:** a design section without
its beat's work product is unwritable, and the submission assembles
them — it cannot substitute for them. The old pipeline's separate
artifacts collapse into these files; submission packs are assembled
from them, never re-written:

```
plans/01-pitch.md                 (beat 1)
plans/02-questionnaire.md         (beat 2)
plans/03-pain-points.md           (beat 2, the tables)
plans/04-ideas.md                 (beat 3)
plans/05-scope-menu.md            (beat 4)
plans/06-technical-proposal.md    (beat 5)
plans/07-acceptance-criteria.md   (beat 5, Gherkin: GIVEN-WHEN-THEN, per feature)
plans/08-story-map.md             (beat 5, the locked contract)
plans/09-ux-specification.md      (beat 7)
plans/10-usability-findings.md    (beat 8)
plans/11-alternatives.md          (beat 5, viva armor, see below)
```

§N in this document refers to section N, the corresponding file in
`plans/`. `plans/README.md` is the registry of record, and the project
Wiki's table of contents mirrors it for grading and public
documentation. Skills such as `/grill` may write additional working
plans alongside the eleven; those are working papers, not sections.
Prose register: under `.agents/` — read it before writing any
of these files.

**No code, ever, before beat 9.** During beats 1–8 the agent resists
the impulse to create code: design discussion only, prose and
diagrams. This is a standing instruction from day one, not a per-prompt
reminder.

## The semester map

Week numbers follow the course schedule; the beats are the workflow's,
the weeks are the course's. Where they collide, the course date wins —
the beats exist to make those dates reachable.

| Beat | Course milestone (week) |
|------|--------------------------|
| 1 Declare | individual Elevator Pitch (wk 1); team formation (wk 2) |
| 2 Explore I | questionnaire (wk 3); Proposal with interview-backed profiles (wk 4), presentations (wk 4–5) |
| 3 Generate | between the Proposal and Scoping (wk 4–5) |
| 4 Scope | Scoping submission + 1-1 per-team pitch (wk 5) |
| 5 Converge | FINAL Story Map + initial project documentation (wk 6) |
| 6 Board | cards exist by the Story Map submission (wk 6); maintained all term |
| 7 UIUX | mockups + usability test script (wk 7); script review (wk 7) |
| 8 Explore II | peer mockup testing in class time (wk 8–9); results (wk 10) |
| 9 Build | Skeletal window wk 10–11 (a no-class work day sits mid-window); Skeletal drop + code reviews (wk 11); MVP spec (wk 12); MVP window wk 12–14; MVP drop + code reviews + final documentation (wk 14) |

The Final UIUX Presentation is §9's artifact presented in class once.
The wk 11 date is the deck-submission deadline; each team then presents
in one of the following slots. No separate work item, but §9 must be
presentation-ready by the Skeletal drop.

## The beats

### Beat 1, Declare: the pitch (week 1, before the team exists)

The course's first pitch is **individual**: each student pitches alone
and posts to the join-us list. Team formation happens the following
week. The agent's beat-1 work therefore starts solo: from the student's
rough idea, draft an elevator pitch (one or two sentences) they can
deliver in class. Once the team forms, the agent redoes the pitch as
the team's: the value proposition skeleton (offerings / pain killers /
benefits), the three-levels-of-functionality mapping (basic UI+CRUD,
advanced platform/third-party APIs, novel functionality), and the team
version recorded in §1, in the team's own words, because it must
survive being said aloud.

### Beat 2, Explore I: stakeholder interviews (the proposal)

**The window is one week**: the questionnaire is due week 3 and the
Proposal, which requires interview-backed stakeholder profiles, is
due week 4. The interviews happen in the gap, so the questionnaire is
drafted the moment the team's idea settles, not after.

The irreducible student work: interview at least `team_size+1` real
people, strangers preferred, in the context of the problem space.

The agent drafts the questionnaire in §2 following the course's hard
rules: open-ended story-eliciting questions only; any "Would you …?"
or yes/no question is a defect; as many questions as the requirements
need, 15–20 minutes per interviewee. The students flesh the
questionnaire out, conduct the interviews, and paste the transcripts or
recordings' text into the repo.

From the transcripts the agent derives the two tables. This is the
pipeline's only fact source and everything downstream is bounded by it:

* **§3a Pain points**, ranked by frequency and importance (sentiment),
  each row backed by a count of interviewees who voiced it, direct
  quotes where they land.
* **§3b Wants/gains**, ranked by preference, same backing.

No row may exist that no interviewee voiced. The agent flags any
requirement idea in later sections that lacks a §3 row as unsourced.

### Beat 3, Generate: ideas, no adversary (divergent)

The agent generates feature ideas that address the §3 pain points and
wants at all three functionality levels, with deeply embedded AI where
the problem earns it (not a chatbot bolted on). **The stance here is
divergent — no critic runs at the idea table.** Critique of raw ideas
suppresses generation; adversarial value is proportional to the maturity
of the artifact under it, so the critic's turn comes at beats 4–5,
against artifacts that already exist. The only permissible evaluative
moves during this beat are option synthesis and clarification;
convergence suggestions are banned until the team invokes them. Beat
advancement is the students' move, never the agent's standing offer.

The generative duties that fill §4 are concrete, and they run **inside
the §3 bound**: never work a single candidate (produce option N+1 before
discussing option 1); mine analogous apps for how they solved the same
stakeholder problem; invert stakeholder-imposed constraints as
hypotheses the team later chooses among (course-spec constraints are
fixed, not invertible); combine pain-point fragments into unified
workflows, the same move beat 4's Value Arch parser will formalize.
Every generated idea must trace to a §3 row; a move that produces an
unsourced idea produces nothing.

One mandatory gate closes the beat: the **self-containment audit**. A
fresh-context session (a brand-new chat, or a subagent with no history; the
"Goldfish" discipline: pass only the document, never the
conversation) reads §1–§4 and must be able to restate what the project
is, for whom, and why. If it cannot, §4 lacks context; the agent adds
the missing detail and re-audits. This gate is the term's protection
against slop and it never gets skipped.

### Beat 4, Scope: the math, the menu, the pick

The agent acts as a strict data parser, with no scoring and no
opinions, and groups the §3a pain points into **Value Arch**es (isolated end-to-end
user workflows), each with a weight from its pain-point rank and its
**Rigorous Features** (components needing cross-session state, complex
transformation, or external dependencies; plain CRUD and UI screens do
not count). Output is exactly a Python dictionary, and the students run
`tools/algorithmic_scoping.py` themselves: paste the dictionary, set
TARGET_CAPACITY (3 for bare-metal stacks, 5 for high-level
abstractions), run.

The script prints the **Mandated Menu**, three mathematically scoped
bases (the Target-Proximity Penalty punishes both weekend hackathons
and enterprise monoliths), plus greedy **stretch-goal** expansions
with their net-new node costs.

Then exactly one critic: a fresh-context session acting as a senior
systems architect critiques the Rigorous-Feature classifications
(undercounted nodes? hidden database or API dependencies?). Substantial
criticism goes back to the agent, which revises the dictionary and the
students re-run the script. One round normally settles it; a second
round runs only on Blocker-level findings.

The team picks its Base Scope from the menu and records the pick and
its defense (shared nodes, weighted stakeholder value) in §5. The
defense is written because it will be spoken: the in-person pitch
defends this choice, and the script output is its evidence.

### Beat 5, Converge: proposal, criteria, story map, contract

With the scope picked, the convergence machinery runs: this is where
`/grill` applies if installed (see `AGENTS.md`), with the
interview working the settled scope:

1. **§6 Technical proposal**: prose and block diagrams, still no code.
The agent proposes the first draft, its draft showing what it
understood is the point, and the team argues it into shape:
   "Why that pattern? I thought the system worked like X…" This
   back-and-forth may take days; rushing it is the classic error.
2. **§7 Acceptance criteria**: GIVEN-WHEN-THEN per feature, each one
   reviewable by a fresh-context reader. Each criterion names the
   specific behavior that static reasoning cannot prove; anything fully
   provable statically gets a proof recorded in §6, not a test.
3. **§8 Story map**: the UX stages of the app; every §6 feature labeled
   with its stage; §7 criteria attached to each feature; the primary
   owner named per feature. The story map focuses on the core value
proposition. Supportive flows (sign-up, login) stay out unless they
   are inextricable from the value being sold.
4. **§11 Alternatives**: for every major architectural decision, the
   two rejected alternatives and why. This section is not bookkeeping:
   it is viva armor (below), and it is the guardrail that keeps later
   implementation sessions from hallucinating decisions the team never
   made.

The `/grill` draft, where used, is working paper; `plans/06-technical-proposal.md`,
`07-acceptance-criteria.md` and `08-story-map.md` are the durable record it is
transcribed into; the interview closes, the documents remain.

The beat closes with a comprehension audit (§1–§8, fresh context)
and, when the proposal's failure modes are operational, such as background
sync, camera or sensor pipelines, and multi-user state, one **required
hostile read**: a fresh-context critic (`design-critic` persona, `Mode:
REVIEW`; the persona lives at `.agents/skills/design-critic/persona.md`,
dispatched via your agent's skill mechanism) hunting faulty assumptions and unmitigated risks in the
technical proposal, its standard bounded by the course's MVP envelope (scalability and
enterprise-hardening are out of scope by contract), so scalability Blockers
for risks the contract tells the team not to mitigate are noise, not
findings. The classes it catches, unstated platform defaults, ordering
assumptions, and state-lifecycle assumptions, are the classes the
naive-reader audit does not: comprehension audits clarity, not risk.
Write the record to `plans/reports/`: the findings first, then the
adjudication. Design decisions are the team's; findings with no material effect on
the product's behavior are the agent's to decide. One dispatch, once; a second round
only on Blockers. Then the
team's confirmation that shared understanding is reached. **The story map is
then the contract**: features are locked; changes require renegotiation;
a dropped feature is replaced, never simply removed.

### Beat 6, the Trello board: the grading substrate

The board is how the instructor grades, so its discipline is mechanical:

* Workspace and board named with the **team name** (not the app name).
* **One card per story-map feature**, its title **byte-identical to the
  §8 feature name**, with no paraphrasing, no abbreviation, word-for-word.
  A missing card or a missing acceptance criterion is a graded penalty.
* Each card carries: the **acceptance criterion** verbatim from §7 in
  its body; its **Skeletal Product / MVP / Stretch Goal label**; a
  **sprint label** with the sprint's start and end dates; and the
  **team member(s) responsible**, roughly evenly distributed. Labels
  carry this information. Restating it in the description instead of
  using labels loses credit.
* Two completed columns exist, and the instructor grades from each in
  turn: **`Skeletal Product Completed`** at the first drop and
  **`MVP Completed`** at the second. An absent or empty column at its
  drop reads as nothing completed, a zero.
* When a feature is complete, its card moves to the applicable
  completed column **and links to the specific lines of code**
  implementing it, each link given a descriptive name. A link to a
  whole file instead of lines is zero credit, and only code committed
  and pushed to the main branch that builds successfully counts.
* At each drop, a partially completed feature splits into two cards;
  features implemented by the same code (or the same functions with
  different arguments) get merged onto one card rather than counted
  twice.

The agent maintains the card text from §7/§8 on request, but the
students move the cards and own the code links.

### Beat 7, Design: UIUX from the story map

The UX specification (§9) is derived from §8 and the pitch, and follows
the course's design constraints: plaintext markdown, mermaid for
wireframe flows, **no full-fidelity screens and no code**; every screen
carries a Goal and a Rationale traceable to a story-map row; Apple HIG
for iOS, Material 3 for Android; supportive flows (account setup,
payments, feedback) excluded unless the value proposition needs them;
a trial/demo flow with a signed-in demo user whenever the app requires
sign-in.

Each screen gets the same self-containment audit as beat 3: a
fresh-context reader summarizes each screen's purpose in two sentences
or less and flags anything untraceable to §8. Only then do visual
mockups get built (per the course's UIUX assignment spec).

### Beat 8, Explore II: the usability study (the second interviews)

The usability test is the term's second interview session, and it runs
the same fact-source discipline as beat 2. The agent drafts the **test
script**, with the same division of labor as the beat-2 questionnaire: the
agent outlines the whole structure, the students flesh it out and own
it. The script has five parts:

1. **Greetings and introduction**: the test is of the app, not of the
   participant; the participant may stop at any time; thinking out loud
   and asking questions is encouraged; a test account is created and
   signed in if the app requires one.
2. **Research questions**: how easily users can do the things the app
   exists for, phrased against the value proposition. These are never
   asked directly; they frame the tasks.
3. **Tasks, one or more per research question**: the participant
   accomplishes X *without being told how*. No sign-in or account tasks;
   mockups and app start on a prepared test account. Tasks trace the
   story map's user journey and cover every screen a task needs, one
   screen at a time — never the flow diagram.
4. **An evaluation metric and expected value per task**: ≤ 20 seconds,
   ≤ 2 clicks, best-possible-from-the-design or team-average, stated.
5. **Qualifying pre-test and de-briefing post-test questionnaires**:
   pre-test classifies participants only, never teaches usage.

A **pilot run** comes before real testing: one member tests another,
every task trialed on camera, each task named before it runs, and no
research question ever answered to the "participant" — doing so zeroes
the pilot. Per the course spec the pilot video is for grading only.

Real tests then run per the course spec: two team members each (leader
and recorder), isolated from each other, ≤20 minutes, recorded,
participants identified on camera.

**§10 records findings per test**: where participants failed, what
they misunderstood, what they said unprompted, read against each task's
metric and expected value. Each finding names the screen and the
story-map row it touches.

Findings fold back into §9: the agent proposes the UX-spec changes the
findings demand, the team chooses among them, the spec updates, and
mockups re-cut. Findings that contradict a locked story-map feature
trigger contract renegotiation, not a silent edit.

### Beat 9, Build: two drops, both after usability

Only now does code exist. This beat is the build procedure — nothing
outside it needs inventing — and it arrives under the rules layer:

* Every run follows the verified-execution protocol
  under an explicit grant. Static Output Only holds by default.
* Each language's style skill loads before writing or reviewing its
  code.
* The debug discipline is absolute, and `/debug` runs only when a bug
  surfaces: a gate failure produces a causal chain before a fix, and a
  fix no arrow predicts is a symptom patch.
* Every §7 acceptance criterion is pinned by an automated test the team
  writes. The tests are readable in ten seconds and comprehensive; they
  cover what the system should do, not the paths that were easy to
  write, and they touch the real thing: the back end and the live LLM,
  not mocks of them.
* Mock data may be used (users, locations, database entries) but must
  live behind the same data path real data flows through. The code
  processes mock data exactly as it processes real data. A feature that
  works only with hard-coded data is a feature that does not work, and
  the course grades it at most 25%.
* The design-critic's unmitigated risks order the Skeletal build: the
  riskiest features first. A spike which runs is not a risk retired — a
  throwaway spike of a risky unknown informs the build; the risk is
  retired when the feature works with real data.

The build runs in two waves, and the course grades each wave with its
own session. **Both drops come after the usability study (beat 8)**,
so the UX spec the code implements is the one that survived testing:

1. **Skeletal Product drop.** The features above the MVP line get
   implemented; completed ones move to `Skeletal Product Completed`
   with line-level code links (beat 6); Skeletal features left over may
   be finished by the MVP drop at the course's late-completion penalty.
   Grading session one: the board, the demo, and the code review. Every
   member is a primary owner of roughly equal code, each with a
   backup speaker.
2. **MVP drop.** The remaining MVP features, the demo flow that needs
   no sign-in if the app has one, and the whole-project video per the
   course spec. Grading session two: the `MVP Completed` column, the
   final demo, and the second code review.

`/review` runs on **code**, after implementation and before each drop's
build, test, and validation; findings change nothing until the team
decides. Card-to-code links are maintained as features complete,
merged/duplicated code is flagged for card merging rather than counted
twice, and the final Wiki documentation (Getting Started, architecture,
LLM usage notes) is assembled from the `plans/` section files, exports
never fresh writing.

## The viva alignment

The team faces **two viva sessions**, one at the Skeletal Product
drop and one at the MVP drop; in both, grading is tracing this
document and the code, not re-reading chat history. The Master
Competency questions ask a member to **pinpoint** where a feature lives
in code, **explain** how it works, **modify** it live, and **justify**
the design. Three consequences the whole workflow is built to serve:

* **Every section must be traceable aloud.** If the team cannot explain
  a §6 paragraph or a §11 rejection in their own words, the agent
  rewrote it for them and the section is not done.
* **§11 exists for the blind-alternative question.** The rejected
  alternatives and their trade-offs are the most-viva'd content in the
  course; they are written to be remembered, not filed.
* **State traces are a deliverable.** For each Gherkin scenario in §7,
  a member should be able to say where the midway state is held and
  which file manages it; beat 9's code-reading practice serves this.
  At the Skeletal Product viva, the traceable surface is whatever the
  first drop implemented; at the MVP viva, the whole story map.

## What this workflow does not remove

The interviews (beats 2 and 8) are the course's point and the
workflow's fact source; no design lightens them. What it removes is
everything around them: the copy-paste between sessions (the agent
holds context; fresh-context audits are one dispatch or one new chat),
the per-artifact critique loops (one critic per beat, second rounds only
on Blockers), and the artifact sprawl (eleven section files, exports as
submissions). The term's workload concentrates where the learning is: talking to
people, making choices, defending them. It drains away from the
busywork.
