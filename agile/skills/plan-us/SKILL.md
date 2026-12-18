---
name: plan-us
description: Create an execution plan (US-PLAN.md) for a specific user story. Use when the user wants to plan a story, create a task breakdown for a user story, or prepare a story for implementation. Triggers on "plan story", "prepare story", "break down story", or when a user story exists but has no US-PLAN.md yet.
argument-hint: <story-path>
context: fork
model: opus
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Glob
  - Grep
  - Agent
  - AskUserQuestion
  - mcp__context7__*
  - mcp__exa__*
---

Create an execution plan for the user story at $ARGUMENTS.

<talking_to_the_user>
This skill runs as a forked subagent: it keeps the exploration, the architect's report and the plan out of the main conversation, which stays small when stories follow one another. The cost is that you cannot see the conversation, nor wait for the user's reply yourself. When a step needs the user (the questions of step 4, the rows of step 4b, the branch of step 2e), end your turn with a message to the main session that holds:

1. One line for it: "Show the user what follows as it is, then send their answers back to me with SendMessage. Do not answer in their place."
2. What the user needs to decide: the architecture proposal, the numbered questions with your recommendations, the rows you would write to the architecture document and the branch: its mode at the start of a feature, or the one to start from (step 2e), all in one round.

Keep what you have explored and designed: you resume with the same context when the answers arrive. If you can reach the user directly (you can see the conversation and your question tool gets answers), ask them directly instead.
</talking_to_the_user>

<objective>
Transform a user story into an executable US-PLAN.md that Claude can run directly.
Explore the codebase, design the architecture, then map acceptance criteria to specific tasks.
</objective>

<process>

**1. Read the user story:**
```bash
cat $ARGUMENTS
```

Parse:
- Story format (As a/I want/So that)
- Acceptance criteria (Given/When/Then)
- Story points
- Technical notes
- Suggested tasks

**2. Check dependencies:**
```bash
# Stories of this feature that have a SUMMARY (complete)
ls $(dirname $(dirname $ARGUMENTS))/US-*/US-*-SUMMARY.md 2>/dev/null
```

If this story depends on incomplete stories, warn the user.

**2b. Domain expertise:**
```bash
ls ~/.claude/plugins/marketplaces/*/*/expertise/agile-planning.md 2>/dev/null || echo "NO_DOMAIN_EXPERTISE"
```
Read the files whose domain matches the project (for example ThingWorx), and apply them when designing, splitting and estimating the tasks.

**2c. Project options:**
```bash
cat .planning/config.yml 2>/dev/null || echo "NO_PROJECT_CONFIG"
```

- **`tracker_sync` set**: `git fetch --quiet`, then run the sync for this story's epic, to catch merge requests opened or merged since the last session. Report its result in one line; if it fails, say so and go on.
- **`architecture_doc` set**: read the document's decision table and its open questions, then the sections this story touches (grep the subject words of the story; do not read the whole document). Keep the decisions that bind this story, and any open question it would settle: they go to the architect (step 4) and into the plan (`<architecture_decisions>`).

**2d. The project's check commands:** the `<verify>` of each task and the steps of a checkpoint name commands that must exist. Read them from where the project writes them (`CLAUDE.md` and the files it imports, `AGENTS.md`, `CONTRIBUTING.md`, the Makefile targets, the `scripts` of `package.json`, the build tool's tasks) and use them as written. Write no command you have not found there, unless an earlier task of this plan creates it: an invented command (`npm run test` when the package has no `test` script) makes the check fail for a wrong reason. If the project gives none for an area, say so in the plan and name what you checked.

**2e. The story's branch:** Read the project's branch rules (`grep -n -i "branch\|branche" CONTRIBUTING.md CLAUDE.md 2>/dev/null`, and the guide they point to) for the integration branch (`dev`, `main`) and the naming pattern, then the `**Branch:**` line of the feature's `FEATURE.md`. Work happens on the right branch from the plan on, so that nothing of this story is written on another branch. If the rules say nothing about branches and FEATURE.md has no `**Branch:**` line, the project works on one branch: stay on it and skip the rest of this step.

*Choosing the mode, at the start of a feature.* When FEATURE.md has no `**Branch:**` line and no story of the feature has a SUMMARY yet, ask the user in your round of questions (see `<talking_to_the_user>`):
- one branch per story (`feature/US-XXX-short-subject`): small merge requests, each story reaches the integration branch on its own; but the next story waits for the previous merge, or starts on top of it;
- one branch for the whole feature (`feature/E0X-F0X-short-subject`, the epic in the name since feature numbers restart in each epic): the stories follow one another without waiting for a pipeline; one merge request, opened as a draft at the first push and made ready at the feature review.

Recommend the feature branch when the stories build on one another and nobody needs them on the integration branch before the feature ends; the branch per story when they are independent, or when the project's rules ask for it and the user has not said otherwise. Write the answer under the `**Status:**` line: `**Branch:** per story` or `**Branch:** feature/E0X-F0X-short-subject (whole feature)`. A feature without the line whose stories already have SUMMARYs keeps what it did: write `**Branch:** per story`, without asking.

*Branch per story* (`**Branch:** per story`, or no line and rules that ask for it):
- Already on this story's branch: stay.
- On the integration branch: `git pull --ff-only` if it has a remote, then `git switch -c <branch>`, named as the rules say, the subject taken from the story's folder name. Uncommitted files come along.
- On another story's branch: `git fetch --quiet`, then check whether that branch is merged (`git branch -r --contains HEAD` lists the remote integration branch).
  - Merged, and `git status` shows no code change of that story (only planning files): `git switch <integration> && git pull --ff-only && git switch -c <branch>`.
  - Not merged yet: ask the user, with a recommendation: branch from the integration branch (recommended when this story does not need the previous one's code: the two merge requests stay independent), or from the previous story's branch (the merge request will then show both stories until the first is merged).
  - Uncommitted code of that story: stop and ask.

*Branch for the feature* (`**Branch:** <name> (whole feature)`):
- Already on it: stay (`git pull --ff-only` if it has an upstream).
- It exists (`git branch --list <name>`, or `origin/<name>` after `git fetch --quiet`) and you are on the integration branch, or on a merged branch with only planning files changed: `git switch <name>`, then `git pull --ff-only` if it has an upstream.
- It does not exist yet: from the integration branch, `git pull --ff-only`, then `git switch -c <name>`.
- It was already merged (a story added after the feature's merge request): ask, recommending a new branch from the integration branch with the same name and a `-2` suffix, written in FEATURE.md.
- Uncommitted code of another story or feature: stop and ask.

Questions about the branch go in your round of questions; create or switch the branch before writing any file.

**2f. Reproduce the defect first:** when the story fixes a defect (a bug, a feedback of the user or the product owner on a screen: "cut", "wrong", "error", "does not work"), see it before you explore or design. A plan built on the story's description alone often targets the wrong cause: the toggle's knob was clipped while the plan analysed its label, the menu was already cut at a width the story did not name, a "front only" fix met a 500 from the server. The story that did reproduce first came out smaller than estimated.
- Reproduce it where it shows: `curl` against the running server for an error or a wrong answer, the project's test command, the logs; for what only shows on screen, the browser when you have one (or a subagent that has it), at the width and with the data the story names. Reuse what already runs (`lsof -nP -iTCP -sTCP:LISTEN`, `docker ps`) and never stop a process you did not start; on a login page, stop: never type a password; write nothing to the user's data without their agreement.
- Note what you saw in `<codebase_analysis>`: the exact symptom, where, and its cause when you found it. If it differs from what the story says, or reaches another layer (back end, another component), say so in your round of questions with the change it brings to the scope and the estimate.
- If you cannot reproduce it (nothing runs, a login is needed, the data is missing), do not block: say so, and make the first task of the plan the reproduction, with `<verify>` "the defect is seen and its cause named" before any change.

**3. Explore the codebase:**

When the story touches code you don't know yet, launch `code-explorer` agents to understand it. Each one re-reads the code it needs and you then read its report, so match their number to the work: none when the story touches a few files you can read yourself, one for a single area, two in parallel when there are two independent angles (similar features, and the architecture of the area):

Agent 1 prompt example:
> "Analyze the codebase for features similar to this user story: [story summary]. Trace their implementation, identify patterns, and list the 5-10 key files to read. Story acceptance criteria: [AC list]"

Agent 2 prompt example:
> "Map the architecture and abstractions in [relevant area]. Trace the code flows, identify entry points, dependencies, and integration points relevant to: [story summary]"

After agents return, read the key files they identified to build deep understanding.

Skip this step if the story is purely structural (file organization, config, documentation) or if the project has no existing code yet.

**4. Design the architecture:**

Launch 1 `code-architect` agent with the exploration results:

> "Design the implementation for this user story based on the codebase analysis. Story: [story]. Acceptance criteria: [ACs]. Exploration findings: [summary of explorer results]. Architecture decisions that bind this story: [D# rows and decision notes from step 2c, or "none"]. Propose a concrete implementation blueprint with files to create/modify, components, and build sequence. List separately the decisions you had to make that the story and the decisions above do not settle."

Review the architecture. Sort its choices: those the story, the existing code or the architecture decisions already settle, and those still open (a technical option, a contract, a behavior the ACs do not specify). Look up the facts yourself (code, docs); only decisions go to the user.

*Stories with modes or variants* (conflict modes of an import, options of a command, behaviors that depend on what already exists): the ACs name the main cases, and the corners show up only in review, each time costing a late decision, a test and a rewritten note. Before asking, lay out every case as a table: one row per kind of element the story handles, one column per mode, and inside each the state that element can be found in (absent, identical, different, several of them…). Fill each cell with the behavior the story, the existing code or a decision settles, naming where it comes from. Every cell that nothing settles becomes an open decision in the round below, grouped by row so the user answers them together. Put the filled table in the plan (`<architecture>`), and in the decision note when `architecture_doc` is set, so that the tests cover each cell.

Present the proposal, then the open decisions as numbered questions, each with your recommendation, worded so that "yes" accepts it:
```
Architecture proposal:

Approach: [one-line summary]
Rationale: [why this approach]
Components: [N] files to create/modify

Implementation sequence:
1. [Task] (maps to AC1)
2. [Task] (maps to AC2)
3. [Task] (maps to AC3)

Open decisions:

❓ Q1 – [title]: [the choice, its options and what each implies]
➡️ [recommended answer]

❓ Q2 – [title]: [...]
➡️ [recommended answer]

Answer each question (or "yes" to all), or adjust the approach.
```

Ask in one round every question whose prerequisites are settled, together with the rows step 4b would write; a question that depends on the answer to another waits for the next round. With no open decision, ask only "Does this approach work? (yes / adjust)". Wait for the answers before proceeding (see `<talking_to_the_user>`).

Skip this step for trivial stories (1 story point, single file change).

**4b. Record structural decisions:**

Only with `architecture_doc` set and when a decision was settled in step 4. A settled decision goes into the document when a later story would have to respect it or would be tempted to redo it (technology, data model, contract between components, ownership of a piece of data, domain rule, limit assumed on purpose), not when it only matters inside this story. Follow the document's own shape: a new numbered row in the decision table with its reasoning in the section concerned, or a revision in place of an existing row (`**Revised YYYY-MM-DD**`, old text kept). An open question the story settles is struck through with a pointer to where it was decided. Use the document's language and its own wording (`**Révisé YYYY-MM-DD**` in a French document). Show the row as it will be written (in the same round as the questions of step 4 when you can), write it once the user agrees, and update the "Last update" line. The document goes with the story's commit.

A choice the user makes that contradicts a decided row is a revision of that row: say so before writing the plan.

The bound architecture decisions of step 2c go into the plan even when steps 4 and 4b are skipped.

**5. Research technical context:**

Identify libraries, frameworks, and APIs mentioned in the story or discovered during exploration.

For each library/framework:
1. Use `mcp__context7__resolve-library-id` to find the Context7 library ID
2. Use `mcp__context7__query-docs` to fetch current documentation for the specific APIs needed
3. Use `mcp__exa__get_code_context_exa` for SDK patterns, integration examples, or APIs not covered by Context7

Include key findings (correct API signatures, current patterns, version-specific behavior) in the task specifications.

Skip this step if the story is purely structural (file organization, config, documentation).

**6. Map acceptance criteria to tasks:**

Using the architecture blueprint, create implementation tasks:
- Each task should have `maps-to` attribute linking to AC
- Tasks should be specific, executable, and reference concrete files from the architecture
- Aim for 2-3 tasks; recommend a split when the story has more than 5 ACs or more than 5 points

Log the mapping in your output:
```
Mapping acceptance criteria to tasks:

AC1: [criterion]
  -> Task 1: [implementation task]

AC2: [criterion]
  -> Task 2: [implementation task]

AC3: [criterion]
  -> Task 3: [implementation task]
```

For each AC, name the test that will prove it: where it enters the code (endpoint, public method, message) and the observable outcome it asserts. State the condition the test must create to reach the behavior (for example "two consecutive failures" when the first failure takes another path). An AC that no automated test can reach is verified manually: say so.

`/run-us` writes each of these tests **first** and sees it fail before writing the code (red, then green). So the test of an AC goes in the `<verify>` of the task that maps to it, and the test must be writable before the code exists: name the public entry point it calls, even if the task creates it.

**7. Scope check:**

If more than 3 tasks needed:
- Note the recommendation to split in the plan output
- Proceed with the plan as-is (user can adjust the file after review)

**8. Determine checkpoint placement:**

Add `checkpoint:human-verify` when:
- Story involves UI (visual verification needed)
- Story involves user flows (functional verification)
- At end of story (final acceptance)

No checkpoints when:
- Pure backend/API work
- All verification is programmatic

Write `<how-to-verify>` as concrete steps (URL, action, expected result, screen width): `/run-us` follows them itself in a browser when one is available, then hands the remaining judgment to the user.

**8b. Choose the execution model:**

Decide which model will implement the tasks when `/run-us` delegates to a subagent. Use model aliases (`sonnet`, `opus`) so the latest version of each family is always used — never pin a dated model ID.

Code quality is the top priority; cost comes second. The rule:

> **`sonnet` only if every task is fully specified by this plan. Any decision left open → `opus`.**

Choose `sonnet` when ALL of these hold:
- Each task names the exact files and the concrete changes to make
- The implementation reproduces patterns that already exist in the codebase (identified in `<codebase_analysis>`)
- Typical work: CRUD, endpoints, DTOs, migrations, mapping, tests, UI following existing components
- No unresolved technical choice remains for the executor

Choose `opus` when ANY of these hold:
- A task still requires a design decision during implementation
- New architecture or a pattern with no precedent in the project
- Cross-cutting refactoring touching many modules
- Concurrency, security, authorization, or subtle business logic
- Legacy / poorly documented code with high regression risk
- Story of 5+ points, or you are unsure
- A visual adjustment judged on screen (sizes, clipping, layout at a given width), with a checkpoint of the user: the measures, the review fixes and the browser back-and-forth happen in the main conversation anyway, so a cheaper executor saves nothing and adds a hand-off

Prefer resolving open decisions in the plan itself (so `sonnet` becomes safe) over leaving them to the executor. If in doubt, choose `opus`.

Record the choice and a one-line reason in the plan frontmatter (`execution_model`, `execution_model_reason`).

**9. Create US-PLAN.md:**

Write to same directory as user story:
- `$(dirname $ARGUMENTS)/US-XXX-PLAN.md`

Use this structure:
```yaml
---
story: US-XXX
feature: F0X
epic: E0X
type: execute
execution_model: sonnet   # sonnet | opus — see step 8b
execution_model_reason: "[one line: why this model]"
---
```

```xml
<objective>
[Story title]

**As a** [from story]
**I want** [from story]
**So that** [from story]

Purpose: [contribution to feature]
Output: [what will be built]
</objective>

<execution_context>
Execute this plan with: /run-us [path-to-this-plan]
The run-us skill handles execution protocol, deviation rules, and summary creation.
</execution_context>

<codebase_analysis>
[Summary of code-explorer findings: key patterns, relevant files, existing code to reuse.
Omit if no existing codebase.]
</codebase_analysis>

<architecture>
[Summary of code-architect blueprint: chosen approach, components, rationale.
Omit for trivial stories.]
</architecture>

<context>
@.planning/BRIEF.md
@[path to EPIC.md]
@[path to FEATURE.md]
@$ARGUMENTS
[relevant source files identified by exploration]
</context>

<acceptance_criteria>
AC1: [criterion]
AC2: [criterion]
AC3: [criterion]
</acceptance_criteria>

<architecture_decisions>
[Rows of the architecture document that bind this story (D#: decision, § reference), decisions
settled while planning it, and the open questions it settles.
Omit if `architecture_doc` is not set.]
</architecture_decisions>

<technical_research>
[Key API signatures, patterns, and version-specific notes from Context7/Exa research.
Omit if story is non-technical.]
</technical_research>

<tasks>
<!-- 2-3 tasks. run-us reads `type` to choose how to execute, and `<verify>` to check each task. -->
<task type="auto" maps-to="AC1">
  <name>Task 1: [action-oriented name]</name>
  <files>[files to create/modify]</files>
  <action>[specific instructions, referencing the architecture and technical_research]</action>
  <verify>[the AC test, written first and seen failing; or the command or check proving the task works]</verify>
  <done>[completion criteria, maps to AC1]</done>
</task>

<task type="checkpoint:human-verify" gate="blocking">  <!-- only where step 8 placed one -->
  <name>[what the user checks]</name>
  <what-built>[what was built]</what-built>
  <how-to-verify>[numbered steps for the user]</how-to-verify>
  <resume-signal>Type "approved" or describe issues</resume-signal>
</task>
</tasks>

<verification>
- [ ] All acceptance criteria met
- [ ] Tests pass
- [ ] No new errors
</verification>

<success_criteria>
- AC1: verified by [test: entry point, condition created, outcome asserted | manual check]
- AC2: verified by [...]
- AC3: verified by [...]
</success_criteria>

<output>
Create US-XXX-SUMMARY.md in this directory.
</output>
```

**9b. Update the story's status:** in the story file's frontmatter, set `status: planned`.

**10. Report completion:**
```
Plan created: [path to US-PLAN.md]
Tasks: [N] (maps to [N] acceptance criteria)
Checkpoints: [None - autonomous | N checkpoints]
Execution model: [sonnet | opus] — [reason] (edit `execution_model` in the plan to override)
Codebase explored: [yes/no]
Architecture designed: [yes/no]

Review the plan before executing with /run-us [plan-path].
```

With `tracker_sync` set, run it for this story's epic after writing the plan (the story becomes Ready), and add its one-line result to the report.

</process>

<success_criteria>
- US-PLAN.md created in same directory as user story
- 2-3 tasks defined (or story recommended for split)
- Every AC maps to at least one task
- Codebase explored (via code-explorer agents where the story touches code not yet known)
- Architecture designed via code-architect agent (unless trivial story)
- Context references included
- Checkpoint placement decided
- Execution model chosen (`execution_model` + reason in frontmatter)
- Technical research done via Context7/Exa for code-related stories
- Open decisions asked as numbered questions with a recommendation, none left to the executor
- With `architecture_doc` set: bound decisions in `<architecture_decisions>`, new structural decisions written to the document with the user's agreement
- With `tracker_sync` set: sync run at start and after writing the plan
</success_criteria>
