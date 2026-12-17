# Workflow: Review a Feature

<required_reading>
**Read these files NOW:**
1. The feature's FEATURE.md (status, story table, acceptance criteria)
2. references/verification.md
3. `.planning/config.yml`, if it exists
</required_reading>

<purpose>
Close a feature whose stories are all done. Each story proved its own acceptance criteria; nobody has
yet checked the feature's own criteria, which are about the whole: the path from end to end, what
the stories only make possible together. `/run-us` leaves a finished feature at `Review` for that
reason, and this workflow brings it to `Complete`. On the way, it looks back at how the feature was
built (the retro) and ahead at the next feature, while what it taught is fresh.

Run it in a fresh session (`/clear`) after the last story is committed: it reads several summaries
and runs the application.
</purpose>

<process>

<step name="find_feature">
If the user asks only for the retro ("retro", "retro F0X"), on a feature already `Complete` or still
at `Review`: go straight to the `retro` step (without offering it: they asked), then to `commit`
with the message `docs(F0X): retro`, and report only the Retro line. The criteria are not checked
again and the status does not change.

Use the feature the user named. Otherwise look for features at `Review`:

```bash
grep -l '^\*\*Status:\*\* Review' .planning/*/*/FEATURE.md
```

One: take it. Several: ask which. None: say so, and offer the features whose stories are all done
but whose status is not `Complete` (finished by hand or with an older version of the skills).

If a story of the table has no summary, the feature is not finished: name the story and stop.
</step>

<step name="check_stories">
The criterion "All user stories pass their individual acceptance criteria" is checked from the
summaries, not run again. For each story, read its "Acceptance Criteria Status" table:
- every AC met, with a "Verified by" that is a test seen failing, a check, or the user: fine;
- an AC failed, left to check, or `(pending /test-us)`: list it.

Show the list. Open ACs do not block the review, but the user decides whether to close them first
(`/test-us`, a fix story) or to record them in ISSUES.md.
</step>

<step name="verify_criteria">
List the other criteria of "Acceptance Criteria (Feature Level)". For each one, work out the steps
that would show it: from the feature's description, the stories' "how to verify" in their plans and
summaries, the README. Sort them as references/verification.md says, and show the user the list
before running anything:

```
Feature criteria to verify:
1. [criterion]: [steps], by [commands | browser | you]
2. [criterion]: left to you ([reason: hardware, another machine, a judgment])
```

Then hand the checkable ones to one verifier subagent (references/verification.md), and show its
evidence lines with what is left to the user.

**STOP and wait** for the user's verdict on each criterion: met, or failed and why.

For a failed criterion, propose what to do, with a recommendation:
- a fix story in this feature (`workflows/create-user-story.md`), when the gap is real work: the
  feature stays at `Review` until it is done;
- an entry in ISSUES.md, when the gap is minor and the user accepts the feature as it is;
- a change of the criterion, when the criterion itself was wrong (the user says so).
</step>

<step name="record_review">
In FEATURE.md:
- check off the criteria that are met;
- add a section after "Acceptance Criteria (Feature Level)":

```markdown
## Feature Review

*Reviewed: [YYYY-MM-DD]*

| Criterion | Result | Evidence |
|---|---|---|
| [criterion] | Met | [evidence line, or "checked by the user"] |
| All user stories pass their ACs | Met | [N] summaries; [open ACs and what was decided, or "none open"] |
```

Write in FEATURE.md's language.
</step>

<step name="retro">
Look back at how the feature was built, to improve the environment Claude works in for the next ones:
not the code, but what made the work slower, riskier or more expensive than it had to be. During a
full review, offer it in one line and skip it if the user declines. If FEATURE.md already has a
`## Retro` section, it was held: skip this step.

Hand the reading to one subagent (general-purpose), so the summaries stay out of this conversation.
Give it the feature's folder and this brief:
- Read, for each story: the summary (Deviations, Code Review, Execution with any model escalation,
  the "Verified By" column), where the fixes asked by the review and the tests are recorded, since
  `/commit-us` makes one commit per story; the plan's task count; the story's commits
  (`git log --oneline --all --grep 'US-XXX'`), for their size and any fix commit after them.
- Read also: the ISSUES.md entries added during the feature; the project's rule files (`CLAUDE.md`,
  `CONTRIBUTING.md`, a coding standards file); its check commands (lint, typecheck, test scripts,
  pre-commit hooks, CI jobs).
- Report findings, most costly first, each with its evidence (story, section, commit) and its
  destination from the table below. Change nothing.

| What came up | Where the fix goes |
|---|---|
| The same mechanical mistake, twice or more (an import shape, a banned API, a naming or file-location rule, a format) | An automated check: a rule in the project's linter, a pre-commit hook or a CI job, whichever its existing checks make cheapest. A check that exists but is not wired, or silently broken, is the finding. A project with no check at all is a finding of its own |
| A judgement the review kept catching (consistency across files, a pattern to follow) | A rule in the file the code-reviewer agent reads: the project's conventions (`CONTRIBUTING.md`, a coding standards file), or `CLAUDE.md` if that is where its rules live |
| Something every session needs from the start (where things are, a command to run) | One short line in `CLAUDE.md`, ideally a pointer to the doc that holds the detail: it is loaded into every session, so it stays small |
| A structural choice made along the way and not recorded | The architecture document (references/architecture-decisions.md) |
| A missing piece of information: logs the agent could not see, a service it could not reach, a server it found stale | The project's docs or a script (how to start it, where the logs are) |
| Estimates far from the work done, for a kind of story | A line in a project file the whole team reads (the conventions, or ROADMAP.md), never Claude's own memory, which stays on one machine; the refinement below uses it |
| A defect of the agile-planning skills themselves | Shown to the user as feedback on the plugin; nothing written in the project |

Show the findings numbered. Open each one with a plain sentence anyone in the team understands: what
goes wrong, and what it cost during the feature. The evidence and the technical cause come after.

```
Retro F0X:
1. [The problem in plain words, and what it cost.]
   Why: [technical cause] ([evidence])
   → [destination]: [proposed change]. Recommended: [yes | no, because…]
2. …
Plugin feedback: [defects of the skills, or "none"]
```

**STOP and wait.** Apply only what the user accepts. A finding that needs real work (writing a lint
rule, wiring a CI job) becomes a story or an ISSUES.md entry rather than work done here; the story
goes in the next feature or a tooling feature, never in the feature being closed, which would then
hold a story without a summary. Record a short section in FEATURE.md, after "Feature Review" or,
when there is none, after the acceptance criteria:

```markdown
## Retro

*Held: [YYYY-MM-DD]*

- [change applied, and where] / [entry or story created]
- Declined: [finding] ([reason, if given])
```

No finding worth a change is a fine answer: write it in one line.
</step>

<step name="refine_next">
Look ahead while what the feature taught is fresh. Read the next feature of the epic (or of the
roadmap) and its stories, and check them against:
- the decisions taken during this feature (decision notes in the architecture document, the
  summaries' "Architecture Decisions"): a story that now contradicts one, or is already done by one;
- what the summaries and the retro learned: deviations, estimates far from the work done, pieces
  found missing;
- ISSUES.md entries added during this feature that belong in the next one.

Propose numbered changes, each with a recommendation: re-estimate, split, merge, drop, add a story,
reorder. Apply only what the user accepts (stories through `workflows/create-user-story.md`). No
change needed is a fine answer: say so in one line.

Skip this step if there is no next feature yet, or if the user declines.
</step>

<step name="close">
Only when every criterion is met or settled (an ISSUES.md entry or a changed criterion):
- FEATURE.md: `**Status:** Complete ([YYYY-MM-DD])`;
- EPIC.md: the feature's row and counts; when every feature of the epic is complete, the epic's
  status is Complete with the date;
- ROADMAP.md: the epic's progress row.

Otherwise the feature stays at `Review`, and the report says what remains.

If `.planning/config.yml` sets `tracker_sync`, run it for this epic: this is when the feature, and maybe the
epic, close in the tracker. Report its result in one line.
</step>

<step name="commit">
Offer to commit the review (references/git-integration.md), unless the project's rules say planning
files go with the next story's merge request: then say they wait there.

```
docs(F0X): feature review
```

Stage FEATURE.md, EPIC.md, ROADMAP.md, ISSUES.md, the stories created or changed by the refinement,
the files the retro changed, and `.planning/gitlab-tickets.json` if the sync changed it. The type `docs` triggers no release.

With a branch for the feature (`**Branch:** <name> (whole feature)` in FEATURE.md), the review is
the last commit of the feature's merge request: commit it on that branch, without waiting for a next
story, and offer two choices:
1. Commit the review
2. Commit, push and mark the feature's merge request ready
With 2, the user's choice is the request to push: `git push`, then `glab mr update <branch> --state
opened --ready` (`gh pr ready` for GitHub), refresh the story lines of its description, give its
link, and run `tracker_sync` again if it is set. Never merge: the user merges once the pipeline is
green, and the feature closes in the tracker at the merge.

When the epic is now complete, offer to tag the release (`git tag`) if the project tags its releases.
</step>

<step name="report">
```
Feature F0X: [Complete | still at Review]
[Branch for the feature: Merge request: [link] (ready | still a draft)]

Criteria: [X]/[Y] met[, [N] left in ISSUES.md]
Stories: [N], [open ACs or "all ACs proven"]
Retro: [N] changes applied[, plugin feedback: …] | skipped
Next feature: [changes applied, or "no change needed"]
[If epic complete:] Epic E0X is now complete!

What's next?
1. Plan the next story (best in a fresh session: /clear, then /plan-us <story-path>)
2. View progress
3. Done for now
```
</step>

</process>

<success_criteria>
- Every feature-level criterion is met, settled by the user, or listed as remaining
- FEATURE.md records the review with its evidence
- The feature is Complete only when nothing remains, and EPIC.md and ROADMAP.md agree
- The retro's findings were shown with their evidence, and only the accepted ones applied
- The next feature was looked at, or the user declined
</success_criteria>
