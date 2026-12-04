---
name: plan-us
description: Create an execution plan (US-PLAN.md) for a specific user story. Use when the user wants to plan a story, create a task breakdown for a user story, or prepare a story for implementation. Triggers on "plan story", "prepare story", "break down story", or when a user story exists but has no US-PLAN.md yet.
argument-hint: <story-path>
context: fork
model: opus
allowed-tools:
  - Read
  - Write
  - Bash
  - Glob
  - Grep
  - Agent
  - AskUserQuestion
  - mcp__context7__*
  - mcp__exa__*
---

Create an execution plan for the user story at $ARGUMENTS.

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

> "Design the implementation for this user story based on the codebase analysis. Story: [story]. Acceptance criteria: [ACs]. Exploration findings: [summary of explorer results]. Propose a concrete implementation blueprint with files to create/modify, components, and build sequence."

Review the architecture and present to the user:
```
Architecture proposal:

Approach: [one-line summary]
Rationale: [why this approach]
Components: [N] files to create/modify

Implementation sequence:
1. [Task] (maps to AC1)
2. [Task] (maps to AC2)
3. [Task] (maps to AC3)

Does this approach work? (yes / adjust)
```

Wait for user confirmation before proceeding.

Skip this step for trivial stories (1 story point, single file change).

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
  <verify>[command or check proving the task works]</verify>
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
</success_criteria>
