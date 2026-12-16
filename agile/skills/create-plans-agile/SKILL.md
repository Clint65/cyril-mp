---
name: create-plans-agile
description: Create Agile project plans with Epic/Feature/User Story structure for a solo developer working with Claude. Use when the user wants to plan or break down a project, organize a backlog into epics, features and user stories, estimate or split stories with story points, create a roadmap, check where the project stands and what comes next, review a feature whose stories are all done (check its criteria against the app, hold a short retro on how it was built, then complete it), or pause and resume planning work with a handoff. Also sets up the project's architecture decisions document and the sync of the planning to GitLab tickets.
argument-hint: [what to plan, or "review F0X", or "retro F0X"]
---

<essential_principles>

<principle name="solo_developer_plus_claude">
You are planning for ONE person (the user) and ONE implementer (Claude).
No teams. No standups. No sprint ceremonies. No coordination overhead.
The user is the product owner. Claude is the builder.
Agile structure without agile ceremony.
</principle>

<principle name="stories_are_prompts">
US-PLAN.md is not a document that gets transformed into a prompt.
US-PLAN.md IS the prompt. It contains:
- Objective (story with As a/I want/So that)
- Context (@file references)
- Acceptance criteria (Given/When/Then)
- Tasks (type, files, action, verify, done, maps-to)
- Verification (overall checks)
- Success criteria (AC mapping)
- Output (US-SUMMARY.md specification)

When planning a user story, you are writing the prompt that will execute it.
</principle>

<principle name="mandatory_workflow">
**Plan and summary are REQUIRED for all stories.**

The formal workflow MUST be followed:
1. `/plan-us <story-path>` - Creates US-XXX-PLAN.md
2. `/run-us <plan-path>` - Executes plan, creates US-XXX-SUMMARY.md
3. `/run-us` also updates FEATURE.md, EPIC.md and ROADMAP.md; the complete-user-story workflow only checks them

**Do NOT:**
- Implement stories directly without a plan
- Mark stories complete without a summary
- Skip the planning step to "save time"

**Why mandatory:**
- Plans ensure quality through explicit task breakdown
- Plans enable AC verification
- Summaries document what was built
- Summaries enable progress tracking
- Skipping creates technical debt and tracking gaps
</principle>

<principle name="scope_control">
Aim for 2-3 tasks per US-PLAN. Split the story when it has more than 5 acceptance criteria or more than 5 points.

**Story point guidance:**
- 1-3 points: Single US-PLAN
- 5 points: Consider splitting
- 8+ points: Must split into multiple stories

See: references/scope-estimation.md
</principle>

<principle name="human_checkpoints">
**Claude automates everything that has a CLI or API.** Checkpoints are for verification and decisions, not manual work.

**Checkpoint types:**
- `checkpoint:human-verify` - Human confirms Claude's automated work (visual checks, UI verification)
- `checkpoint:decision` - Human makes implementation choice (auth provider, architecture)

**Rarely needed:** `checkpoint:human-action` - Only for actions with no CLI/API

If a step can be done through a CLI, an API or a tool, Claude does it; the human only verifies and decides.

See: references/checkpoints.md, references/cli-automation.md
</principle>

<principle name="deviation_rules">
Plans are guides, not straitjackets. `/run-us` holds the deviation rules: bugs, missing critical pieces and blockers are fixed and documented, architectural changes stop for the user, enhancement ideas go to ISSUES.md. Every deviation is documented in US-SUMMARY.md.
</principle>

<principle name="agile_without_ceremony">
Structure without overhead:
- Epics for grouping related value
- Features for coherent functionality
- User stories for deliverable increments
- Story points for relative sizing

NO:
- Sprint planning meetings
- Daily standups
- Sprint retrospectives (a feature's review looks back instead, at the environment Claude works in)
- Velocity tracking ceremonies
- Burndown charts

Ship story by story. Track progress in ROADMAP.md and FEATURE.md.
</principle>

<principle name="context_awareness">
A story costs a lot of context in the main conversation (above all `/run-us`: review, AC verification, summary), and Claude Code compacts it automatically when it fills, losing details. Everything a story needs lives in files (`.planning/`, the plan, the summary, the architecture document), so a fresh session loses nothing: after a story is committed, suggest starting the next one in a fresh session (`/clear`, then `/plan-us <story-path>`). Create a handoff (workflows/handoff.md) when the user pauses in the middle of a story.

`/plan-us` runs as a forked subagent. When it comes back with a proposal and numbered questions, show them to the user as they are, and send the user's answers back to it with SendMessage: never answer in the user's place.
</principle>

<principle name="user_gates">
Never charge ahead at critical decision points. Use gates:
- **AskUserQuestion**: Structured choices (2-4 options)
- **Inline questions**: Simple confirmations
- **Decision gate loop**: "Ready, or ask more questions?"

Mandatory gates:
- Before writing US-PLAN.md (confirm task breakdown)
- After story point estimation
- On verification failures

See: references/user-gates.md
</principle>

<principle name="git_versioning">
All planning artifacts are version controlled. Commit outcomes, not process.

- Check for repo on invocation, offer to initialize
- Commit at: initialization, story completion (`/commit-us`), handoff
- Planning files (EPIC.md, FEATURE.md, stories, plans) go with the next story commit, not in commits of their own: those would be noise, and a `feat(F0X)` commit would trigger an empty release. The one exception is the feature review, committed as `docs(F0X): feature review` (no release)
- Commit format: Angular Conventional Commits, story ID as scope: `feat(US-XXX): [story title]`

See: references/git-integration.md
</principle>

<principle name="project_options">
`.planning/config.yml` turns on two optional behaviors, per project:
- `architecture_doc`: a document of architecture decisions that outlives the stories. Planning reads it and respects it, and every structural decision lands in it, with the user's agreement.
- `tracker_sync`: a command that reports the planning to GitLab, run at each change of state of a story.

Without the file, the skills behave as before. See: references/project-config.md
</principle>

</essential_principles>

<context_scan>
**Run on every invocation** to understand current state:

```bash
# Check git status
git rev-parse --git-dir 2>/dev/null || echo "NO_GIT_REPO"

# Check for planning structure
ls -la .planning/ 2>/dev/null
ls -la .planning/E*/ 2>/dev/null

# Find any continue-here files
find .planning -name ".continue-here.md" -type f 2>/dev/null

# Check for existing artifacts
[ -f .planning/BRIEF.md ] && echo "BRIEF: exists"
[ -f .planning/ROADMAP.md ] && echo "ROADMAP: exists"

# Project options (architecture document, tracker sync)
cat .planning/config.yml 2>/dev/null || echo "NO_PROJECT_CONFIG"
```

**If `tracker_sync` is set** and a current epic is known: `git fetch --quiet`, then run the sync (confirm the command with the user first, unless already confirmed in this conversation) for
that epic, to catch merge requests opened or merged since the last session
(references/project-config.md).

**If NO_GIT_REPO detected:**
Inline question: "No git repo found. Initialize one? (Recommended for version control)"
If yes: `git init`

**Present findings before intake question.**
</context_scan>

<domain_expertise>
Sibling plugins in the same marketplace may ship domain expertise files that enrich planning.
Convention: each plugin stores its agile expertise in `<plugin>/expertise/agile-planning.md`.

List them in the installed marketplaces:

```bash
ls ~/.claude/plugins/marketplaces/*/*/expertise/agile-planning.md 2>/dev/null || echo "NO_DOMAIN_EXPERTISE"
```

If expertise found and relevant to the project, confirm with user before loading:
```
Found domain expertise: [list]. Load for planning? (Y / none)
```

If loaded, read each expertise file and use its principles during roadmap and story creation (estimation adjustments, acceptance criteria patterns, story splitting guidance, architecture constraints). `/plan-us` reads the same files on its own when it writes a plan.
If no expertise files found, skip entirely.
</domain_expertise>

<intake>
Based on scan results, present context-aware options:

**If handoff found:**
```
Found handoff: .planning/EXX-name/.continue-here.md
[Summary of state from handoff]

1. Resume from handoff
2. Discard handoff, start fresh
3. Different action
```

**If agile structure exists:**
```
Project: [from BRIEF or directory]
Epic: E0X - [name] ([status])
Feature: F0X - [name] ([X]/[Y] stories complete)
Current story: US-XXX - [name]

What would you like to do?
1. Continue current story
   [If the current feature is at Review (all its stories done), instead:]
1. Review feature F0X (check its criteria against the app, then complete it)
2. Plan next story
3. Define more stories for current feature
4. Create handoff (stopping for now)
5. View progress
6. Project options (architecture document, GitLab sync)
7. Something else
```

**If no planning structure:**
```
No planning structure found.

What would you like to do?
1. Start new project (create brief)
2. Create agile roadmap with epics
3. Jump straight to epic/feature/story definition
4. Get guidance on approach
5. Project options (architecture document, GitLab sync)
```

**Wait for response before proceeding.**
</intake>

<routing>
A number answers the menu that was shown; words route the same way from any menu.

| Handoff menu | Structure menu | No-structure menu | Words | Action |
|---|---|---|---|---|
| 1 | | | "resume" | `workflows/resume.md` |
| 2 | | | "discard handoff" | Delete the `.continue-here.md` file, run the context scan again and show the menu that now applies |
| 3 | 7 | | "something else" | Ask what the user wants, then route by words |
| | 1 | | "continue" | Current story: apply the execute/run routing below |
| | 1 (feature at Review) | | "review", "review feature", "revue", "retro F0X" (the retro alone, also on a Complete feature) | `workflows/review-feature.md` |
| | 2 | | "plan next", "plan story", "plan us" | Invoke `/plan-us <story-path>` for the next story without a plan |
| | 3 | | "story", "user story", "define story" | `workflows/create-user-story.md` |
| | 4 | | "handoff", "pack up", "stopping" | `workflows/handoff.md` |
| | 5 | | "progress", "where are we", "what's next" | Read ROADMAP.md and the current FEATURE.md, show epics, features and stories with their status, then present the menu again |
| | 6 | 5 | "options", "config", "architecture", "gitlab", "tickets" | `workflows/setup-project.md` |
| | | 1 | "brief", "new project", "start" | `workflows/create-brief.md` |
| | | 2 | "roadmap", "epics" | `workflows/create-roadmap-agile.md` |
| | | 3 | "epic", "feature" | `workflows/create-epic.md` or `workflows/create-feature.md`, as the user says (a story needs its feature first) |
| | | 4 | "guidance", "help" | `workflows/get-guidance.md` |
| | | | "execute", "run", "build", "implement" | See routing logic below |
| | | | "complete", "done", "finish story" | `workflows/complete-user-story.md` |

**Routing for "execute/run/build/implement":**
1. Check if US-XXX-PLAN.md exists for the story
2. **If plan exists:** invoke `/run-us <plan-path>`
3. **If NO plan:** invoke `/plan-us <story-path>` first

```
No plan found for US-XXX.

Plan is required before implementation.
Run: /plan-us <story-path>
```

**Critical:**
- Story execution requires a plan (mandatory workflow)
- Use `/run-us` for execution (context efficiency)
- Do NOT implement stories without plans

**After reading the workflow, follow it exactly.**
</routing>

<hierarchy>
The agile planning hierarchy:

```
BRIEF.md              -> Human vision (you read this)
    |
ROADMAP.md            -> Epic structure (overview)
    |
EPIC.md               -> Epic definition + features
    |
FEATURE.md            -> Feature definition + stories
    |
US-XXX.md             -> User story (As a/I want/So that + AC)
    |
US-XXX-PLAN.md        -> THE PROMPT (Claude executes this)
    |
US-XXX-SUMMARY.md     -> Outcome (existence = story done)
```

**Rules:**
- Roadmap requires Brief (or prompts to create one)
- Epics can be created from roadmap
- Features belong to epics
- User stories belong to features
- US-PLAN.md IS the execution prompt
- US-SUMMARY.md existence marks story complete
- Each level can look UP for context
</hierarchy>

<output_structure>
All planning artifacts go in `.planning/`:

```
.planning/
├── config.yml                         # Project options (optional)
├── BRIEF.md                           # Human vision
├── ROADMAP.md                         # Epic structure + tracking
├── ISSUES.md                          # Deferred enhancements log
├── E01-authentication/                # Epic folder
│   ├── EPIC.md                        # Epic definition
│   ├── F01-login/                     # Feature folder
│   │   ├── FEATURE.md                 # Feature definition
│   │   ├── US-001-basic-login/        # User story folder
│   │   │   ├── US-001.md              # User story definition
│   │   │   ├── US-001-PLAN.md         # Execution plan
│   │   │   └── US-001-SUMMARY.md      # Outcome
│   │   └── US-002-remember-me/
│   │       ├── US-002.md
│   │       ├── US-002-PLAN.md
│   │       └── US-002-SUMMARY.md
│   └── F02-registration/
│       ├── FEATURE.md
│       └── US-003-signup/
│           └── ...
└── E02-dashboard/
    └── ...
```

**Naming convention:**
- Epics: `EXX-name/` (e.g., E01-authentication/)
- Features: `FXX-name/` (e.g., F01-login/)
- Story folders: `US-XXX-name/` (e.g., US-001-basic-login/)
- Stories: `US-XXX.md` (e.g., US-001.md)
- Plans: `US-XXX-PLAN.md` (e.g., US-001-PLAN.md)
- Summaries: `US-XXX-SUMMARY.md` (e.g., US-001-SUMMARY.md)
</output_structure>

<reference_index>
All in `references/`:

**Structure:** scope-estimation.md
**Patterns:** checkpoints.md, cli-automation.md, verification.md (checks by a verifier subagent)
**Process:** user-gates.md, git-integration.md
**Project options:** project-config.md (`.planning/config.yml`), architecture-decisions.md, gitlab-tracker.md
</reference_index>

<templates_index>
All in `templates/`:

| Template | Purpose |
|----------|---------|
| brief.md | Project vision document |
| roadmap-agile.md | Epic-based roadmap with progress |
| epic.md | Epic definition |
| feature.md | Feature definition + story list |
| user-story.md | User story with AC |
| continue-here.md | Context handoff format |
| architecture.md | Architecture decisions document |
</templates_index>

<workflows_index>
All in `workflows/`:

| Workflow | Purpose |
|----------|---------|
| create-brief.md | Create project vision document |
| create-roadmap-agile.md | Define epics from brief |
| create-epic.md | Define epic with features |
| create-feature.md | Define feature with stories |
| create-user-story.md | Define user story with AC |
| complete-user-story.md | Check a finished story is recorded everywhere |
| review-feature.md | Check a finished feature's criteria against the app, retro, look ahead, complete it |
| handoff.md | Create context handoff for pausing |
| resume.md | Load handoff, restore context |
| get-guidance.md | Help decide planning approach |
| setup-project.md | Turn on the architecture document and the GitLab sync |
</workflows_index>

<success_criteria>
Planning skill succeeds when:
- Context scan runs before intake
- Appropriate workflow selected based on state
- US-PLAN.md IS the executable prompt (not separate)
- Hierarchy is maintained (brief -> roadmap -> epic -> feature -> story)
- Handoffs preserve full context for resumption
- Deviations handled automatically per embedded rules
- All work fully documented in US-SUMMARY.md
- Stories are planned by `/plan-us` and executed by `/run-us`, never implemented from this skill
</success_criteria>
