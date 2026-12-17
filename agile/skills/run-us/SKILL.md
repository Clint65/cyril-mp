---
name: run-us
description: Execute a US-PLAN.md file (user story implementation plan). Use when the user wants to implement, build, execute, or run a planned user story. Triggers on "run story", "execute plan", "implement story", "build story", or when a US-PLAN.md exists and the user wants to start coding.
argument-hint: <plan-path>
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
  - ToolSearch
  - mcp__claude-in-chrome__*
  - mcp__Claude_Browser__*
---

Execute the user story plan at $ARGUMENTS using **intelligent segmentation** for optimal quality.

<objective>
Run a US-PLAN.md file, implementing all tasks and creating US-SUMMARY.md.
Maintain consistent quality through intelligent execution strategies.
</objective>

<process>

**1. Verify plan exists and is unexecuted:**
```bash
cat $ARGUMENTS
```

Check if corresponding SUMMARY exists:
```bash
ls $(dirname $ARGUMENTS)/$(basename $ARGUMENTS -PLAN.md)-SUMMARY.md 2>/dev/null
```

If SUMMARY exists: "This story appears complete. Re-run anyway? (yes / no)"
If plan doesn't exist: Error and exit.

**1b. The story's branch:** `/plan-us` normally created it. Check it before writing any code, in case the plan was made elsewhere or the branch changed since. Read the `**Branch:**` line of the feature's `FEATURE.md`, then the project's branch rules (`grep -n -i "branch\|branche" CONTRIBUTING.md CLAUDE.md 2>/dev/null`, and the guide they point to). Neither says anything about branches: stay on the current one.

*Branch for the feature* (`**Branch:** <name> (whole feature)`): be on that branch. On the integration branch (`dev`, `main`) with no uncommitted code: `git switch <name>` if it exists (locally or as `origin/<name>` after `git fetch --quiet`), otherwise `git pull --ff-only && git switch -c <name>`. Anything else: stop and ask.

*Branch per story* (`**Branch:** per story`, or no line and rules that ask for it, for example `feature/US-XXX-short-subject` from `dev`):
- Already on this story's branch: stay.
- On the integration branch (`dev`, `main`): `git pull --ff-only` if it has a remote, then `git switch -c <branch>`, named as the rules say, the subject taken from the story's folder name. Uncommitted files come along.
- On another story's branch: `git fetch --quiet`, then check whether that branch is merged (`git branch -r --contains HEAD` lists the remote integration branch).
  - Merged, and `git status` shows no code change of that story (only planning files): `git switch <integration> && git pull --ff-only && git switch -c <branch>`.
  - Not merged yet: ask the user, with a recommendation: branch from the integration branch (recommended when this story does not need the previous one's code: the two merge requests stay independent), or from the previous story's branch (the merge request will then show both stories until the first is merged).
  - Uncommitted code of that story: stop and ask.

**2. Parse plan and determine execution strategy:**

Read the plan and extract:
- `<objective>` section
- `<execution_context>` files to load
- `<context>` files to reference
- `<acceptance_criteria>` to verify
- `<architecture_decisions>` the implementation must respect (absent in older plans)
- `<tasks>` to execute
- `<verification>` checklist
- `<success_criteria>` AC mapping
- `execution_model` from the YAML frontmatter (`sonnet` | `opus`)

**Execution model resolution:**
- Use the plan's `execution_model` value as the `model` parameter of every implementation subagent you spawn (Strategies A and B).
- If the field is missing (plans created before this field existed) or has an unexpected value → use `opus`. Never silently downgrade.
- Always pass the alias (`sonnet` / `opus`), never a dated model ID, so the latest version is used.
- Announce it: `Execution model: [model] — [execution_model_reason or "default (field missing)"]`

Read `.planning/config.yml` (`cat .planning/config.yml 2>/dev/null`): `architecture_doc` gives the architecture decisions document (step 6).

Analyze checkpoint structure:
```bash
grep "type=\"checkpoint" $ARGUMENTS
```

Before executing, set `status: in_progress` in the story file's frontmatter (`US-XXX.md`, next to the plan), and set the story to "In progress" in FEATURE.md's story table.

**3. Determine routing strategy:**

**A. Fully Autonomous (no checkpoints):**
- All tasks are `type="auto"`
- Can execute in subagent with fresh context
- Spawn Agent to execute the plan tasks
- Main context then reviews, verifies the ACs and creates the SUMMARY (steps 7-9)

**B. Segmented Execution (verify-only checkpoints):**
- Has `checkpoint:human-verify` but no decisions that affect later tasks
- Execute segments between checkpoints via subagent
- Return to main for verification
- Continue after approval

**C. Decision-Dependent (has decision checkpoints):**
- Has `checkpoint:decision` that affects implementation
- Execute entirely in main context
- Decisions inform subsequent tasks

**4. Execute based on strategy:**

**For Strategy A (Fully Autonomous):**
```
This plan has no checkpoints - executing autonomously.

Spawning subagent to implement: [story title]
```
- Use Agent tool to spawn execution, with `model` set to the resolved execution model
- Subagent runs the plan tasks and reports back (does NOT create SUMMARY)
- Give the subagent the task execution protocol of step 5 (red before green for the AC tests) and the plan's `<architecture_decisions>`
- Instruct the subagent: if it meets a decision the plan does not settle, an architectural issue (Rule 4), or a task that would break an architecture decision, it must STOP and report it instead of improvising
- Ask it to report, for each AC test, the assertion failure it saw before writing the code, and the choices it made that the plan did not dictate (a trade-off, a limit assumed on purpose): they feed the decision notes of step 6
- After subagent returns, continue in main context for: code review (step 7), AC verification (step 8), and SUMMARY creation (step 9)

**Escalation (quality guard):** if a `sonnet` subagent reports an unresolved decision, cannot make a task's `<verify>` pass, or returns visibly incomplete work, do NOT accept it as is. Resume the remaining/failed tasks with a new subagent using `model: opus` (or handle them in main context), and note the escalation under "Deviations from Plan" in the SUMMARY.

**For Strategy B (Segmented):**
For each segment between checkpoints:
1. Execute auto tasks via subagent (`model` = resolved execution model; same briefing and escalation rule as Strategy A)
2. Hit checkpoint - display verification request
3. Wait for user approval
4. Continue to next segment

**For Strategy C (Decision-Dependent):**
Execute tasks sequentially in main context (the session's model is used; `execution_model` does not apply):
1. Announce each task
2. Load files, execute action
3. Run verification
4. At checkpoints: stop and wait
5. Continue based on responses

**5. Task execution protocol:**

For each `type="auto"` task:
```
════════════════════════════════════════
Task [N]/[Total]: [Task name]
════════════════════════════════════════

Files: [files from task]
Action: [executing...]
```

**Before writing code**, look up current documentation:
1. Check the plan's `<technical_research>` section for pre-fetched API references
2. If the task uses libraries/frameworks not covered by the research, or if more detail is needed:
   - Use `mcp__context7__resolve-library-id` + `mcp__context7__query-docs` for library documentation
   - Use `mcp__exa__get_code_context_exa` for SDK patterns, integration examples, or recent API changes
3. Use the fetched documentation to write code with correct, current API signatures

Skip this lookup for non-code tasks (config changes, file moves, documentation).

**Then execute, red before green:**
1. Read specified files.
2. **Red.** When the task's `<verify>` names an AC test, write that test first, then the minimal skeleton it needs to run: the module, the function or the route exists and returns a wrong or empty result. Run it: it must fail **on an assertion**, for the reason the AC names (the behavior is missing). A failure on a missing module, an import or a broken setup proves only that the file does not exist yet, not that the test checks the behavior: write the skeleton and run it again. Note the assertion failure.
3. **Green.** Execute the `<action>` using up-to-date API references. Run the test again: it passes. Do not add code the action does not ask for.
4. Run the other checks of `<verify>`, and the existing tests of the area touched.
5. Confirm done criteria.

One AC test at a time when a task maps to several ACs. No test first for a non-code task, or for an AC the plan verifies manually. Refactoring waits for the review (step 7).

For `type="checkpoint:human-verify"`:

**Check it yourself first.** Most checkpoint steps are things you can do: start the app, call the API with `curl`, read the logs, and, with a browser, open the page, follow the steps, look at the layout at phone width, read the console and the network calls. Doing them yourself catches the obvious failures before the user spends time on them, and turns the checkpoint into a review of evidence rather than a to-do list.

**Hand the checks to a verifier subagent.** Screenshots, page reads and server logs are heavy (a screenshot alone costs over a thousand tokens), and this conversation only needs their verdict. Spawn one Agent (general-purpose) per checkpoint with the checkpoint's `<what-built>` and `<how-to-verify>`, how to start the project (from the plan or the README), and the protocol below.

**Before spawning it, settle what it cannot ask about.** The verifier cannot talk to the user, so check its prerequisites here:
- **What is already running.** List the listening ports and the containers (`lsof -nP -iTCP -sTCP:LISTEN`, `docker ps`). A server the steps need may already run, started by the user. A dev server that reloads the code (watch mode, hot reload) serves the changes; one that does not (a built image, a compiled binary) and started before the changes is stale. When unsure, check that it serves the change (a new endpoint answers, a new label shows). Never stop a process you did not start: ask the user to restart it, or for permission to restart it yourself. Give the verifier the servers to reuse (URL, port). If the steps write data, reuse a server of the user only with their agreement, since it writes to their own database.
- **A login.** If the application asks for one, the verifier uses the user's own browser session and never types a password: ask the user to be logged in before you spawn it.

Then brief it:

1. Sort the steps of `<how-to-verify>`: those a command can check (start, `curl`, logs, files), those that need a page in a browser, and those only the user can judge (taste, hardware, a native app). For page steps, look for a browser tool: Claude in Chrome (`mcp__claude-in-chrome__*`) or the desktop app's built-in browser (`mcp__Claude_Browser__*`). If they are deferred, load the ones you need in one ToolSearch call. Without a browser, page steps stay with the user.
2. Start what the steps need and is not running yet (dev server, API) in the background, on a port the user is not using, note its PID, and wait until it answers. In a browser, open a new tab rather than reusing one of the user's. If a login page shows, stop there and report it: never type a password.
3. Follow each step you can: run the commands; in the browser, navigate, click, fill forms, resize the window to phone width when the story is about responsive layout (note its size first, with `window.outerWidth` and `window.outerHeight`, to restore it), take a screenshot of each state the steps name, and read the console for errors. Do not click anything that opens a browser dialog (alert, confirm): it blocks the browser tools.
4. Stop what you started, by PID or port, never with a pattern that could kill the user's own processes. Put the browser window back to its size and close your tab.
5. Do not change the project's files: verify and report.
6. Report, for each step: checked, failed, or left to the user; one line of evidence (the decisive line of a command output, what a screenshot shows, the console errors); and say whether a browser tool was available.

When it returns:
- A step failed and the fix is within the task (Rule 1): fix it the way the task was built (the execution subagent in Strategies A and B, this conversation in C), then send the verifier back on the failed steps only.
- It had no browser (no tool, or the extension not connected) and one is available now, for instance after the user reconnected it: send the verifier back on the page steps only. Follow them yourself only if a verifier cannot reach a browser you can reach.

Then show the checkpoint with what was verified, step by step, with its evidence lines, and what is left to the user (what could not be checked, or a judgment only they can make). If the user wants to see a page, take that screenshot here. The user still approves: the checks inform the decision, they do not replace it.

```
════════════════════════════════════════
CHECKPOINT: Verification Required
════════════════════════════════════════

Task [N] of [Total]: [Name]

I built: [what-built content]

[If you checked steps yourself:]
Checked:
- [step]: [result: its evidence line]
Left to you:
- [what you could not check, or "nothing: a quick look is enough"]

[Otherwise:]
How to verify:
[how-to-verify content]

[resume-signal content]
════════════════════════════════════════
```
**STOP and wait for response.**

**6. Apply deviation rules during execution:**

- **Rule 1:** Bug found -> fix immediately, document
- **Rule 2:** Missing critical -> add immediately, document
- **Rule 3:** Blocker -> fix immediately, document
- **Rule 4:** Architectural change needed -> STOP, ask user. A task that would contradict a row of `<architecture_decisions>` is an architectural change.
- **Rule 5:** Enhancement idea -> log to ISSUES.md, continue

**Record architecture decisions** (only with `architecture_doc` set): a decision taken during the build that a later story would have to respect (Rule 4 answers, a trade-off chosen in the code, a limit assumed on purpose) goes into the document as a decision note at the end of the section it concerns: `### Decision note: US-XXX ([title], implemented)`, with the mechanism, the reason and the trade-offs. A change to a decided row is a revision in place (`**Revised YYYY-MM-DD**`, old text kept). Write in the document's language and with its own wording (for example `### Note de décision — US-XXX` in a French document). Show the note to the user before writing it, and update the "Last update" line.

**7. Quality review (code-reviewer agent):**

After all tasks are implemented, launch a `code-reviewer` agent to review the changes:

> "Review all changes of this user story implementation: `git diff HEAD` plus the new untracked files (`git ls-files --others --exclude-standard`) [in a repository with no commit yet (`git rev-parse --verify HEAD` fails): every untracked file, read in full]. Acceptance criteria to verify: [list ACs from plan]. Architecture decisions to respect: [the plan's `<architecture_decisions>`, or "none"]. Check for bugs, code quality, project conventions, tests that could not fail, contradictions with the architecture decisions, and whether the implementation satisfies each AC. Report every issue with confidence >= 50, with its score."

Present the review findings to the user:
```
════════════════════════════════════════
CODE REVIEW: [story title]
════════════════════════════════════════

Verdict: [APPROVE | APPROVE WITH FIXES | REQUEST CHANGES]

[Critical issues if any]
[Important issues if any]
[Minor issues if any]

AC alignment:
- AC1: [PASS/FAIL]
- AC2: [PASS/FAIL]

What do you want to do?
1. Fix issues now
2. Fix later (record them in the summary's Code Review section and continue)
3. Skip review findings
════════════════════════════════════════
```

If the user chooses to fix: apply the fixes, then re-run the reviewer if needed.

Skip this step if:
- The story is non-code (documentation, config only)
- `git status --porcelain` is empty (nothing to review)

**8. Verify acceptance criteria:**

After review (or after implementation if review was skipped):
```
Acceptance Criteria Verification:

AC1: [criterion]
  Status: PASS | FAIL
  Verified by: [method]

AC2: [criterion]
  Status: PASS | FAIL
  Verified by: [method]

[All criteria status...]
```

If any FAIL: Report and ask how to proceed.

"Verified by" may name a test only if that test was seen failing for the reason the AC names: in the red step of step 5, on an assertion (write `[test] (red before code: [assertion that failed])`, unless the test was changed after its red run, by a review fix for instance), or with the behavior broken. A red run that failed on a missing module or import does not count. A test that never failed proves nothing. Otherwise give the actual method (build, manual check), or name the test and write `[test] (pending /test-us)`.

**9. Create US-SUMMARY.md:**

Write to same directory as plan:
```markdown
# US-XXX: [Story Title] Summary

**[Substantive one-liner]**

## Story Completed

**As a** [from story]
**I want** [from story]
**So that** [from story]

## Acceptance Criteria Status

| AC | Description | Status | Verified By |
|----|-------------|--------|-------------|
| AC1 | [brief] | Done | [method] |
| AC2 | [brief] | Done | [method] |

## Accomplishments

- [Key outcome 1]
- [Key outcome 2]

## Files Created/Modified

- `path/to/file.ts` - [description]

## Execution

Model: [sonnet | opus] ([reason]) [— escalated to opus for: task N, if any]

## Deviations from Plan

[None | list deviations per rules]

## Architecture Decisions

[None | D#: decision or decision note added or revised, with its § in the architecture document]

## Code Review

[Review verdict: APPROVE / APPROVE WITH FIXES / REQUEST CHANGES / Skipped]
[Issues found and resolved, if any]

---
*Story: US-XXX*
*Completed: [date]*
```

**10. Update tracking files:**

`/run-us` owns these updates; the hub's complete-user-story workflow only checks them.

- The story file (`US-XXX.md`): set `status: done` in its frontmatter.
- FEATURE.md (`$(dirname $(dirname $ARGUMENTS))/FEATURE.md`): in the story table, set the story's status to Complete with today's date, and update the totals. When every story of the feature is complete, set the feature's status to `Review`, not Complete, and leave its acceptance criteria unchecked: the feature review (`/create-plans-agile review F0X`) checks them against the application and completes the feature.
- EPIC.md: update the feature's story and point counts. The epic's status changes only with the feature review.
- ROADMAP.md: update the epic's progress row.

**11. Report completion:**
```
════════════════════════════════════════
STORY IMPLEMENTED: US-XXX
════════════════════════════════════════

[Substantive one-liner]

Acceptance Criteria: [X]/[X] met
Files: [N] created/modified
Deviations: [None | X logged]

Summary: [path to SUMMARY]

Changes are NOT committed yet.

What's next?
1. Commit this story (/commit-us)
2. Commit, push and open the merge request (/commit-us, then push and merge request)
   [Branch for the feature: 2. Commit and push to the feature's branch (/commit-us; its merge request opens as a draft, ready at the feature review)]
3. Add tests for this story first (/test-us): edge cases, error paths, and the failure proof of any AC test marked `pending /test-us`
4. Plan next story (after committing this one, best in a fresh session: /clear, then /plan-us <story-path>)
[If this was the last story of the feature, instead of 4:]
4. Review the feature (after committing this one, in a fresh session: /clear, then /create-plans-agile review F0X)
5. Done for now
════════════════════════════════════════
```

**Do NOT auto-commit.** User decides when to commit via `/commit-us`. With option 2, tell `/commit-us` that the user asked to push and open the merge request: their choice in this menu is the request that allows it.

</process>

<success_criteria>
- All tasks executed
- All checkpoints passed
- Code review completed via code-reviewer agent (unless non-code story)
- All acceptance criteria verified
- US-SUMMARY.md created
- Tracking files updated
- User offered test/commit options
- Code tasks used Context7/Exa for current API references
- Each AC test was written first and seen failing for the reason the AC names, then made to pass
- With `architecture_doc` set: no architecture decision broken without the user's agreement, decisions taken during the build recorded as decision notes
</success_criteria>
