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
reason, and this workflow brings it to `Complete`.

Run it in a fresh session (`/clear`) after the last story is committed: it reads several summaries
and runs the application.
</purpose>

<process>

<step name="find_feature">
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

<step name="refine_next">
Look ahead while what the feature taught is fresh. Read the next feature of the epic (or of the
roadmap) and its stories, and check them against:
- the decisions taken during this feature (decision notes in the architecture document, the
  summaries' "Architecture Decisions"): a story that now contradicts one, or is already done by one;
- what the summaries learned: deviations, estimates far from the work done, pieces found missing;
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

If `.planning/config.yml` sets `tracker_sync`, run it for this epic (confirm the command with the
user first, unless already confirmed in this conversation): this is when the feature, and maybe the
epic, close in the tracker. Report its result in one line.
</step>

<step name="commit">
Offer to commit the review (references/git-integration.md):

```
docs(F0X): feature review
```

Stage FEATURE.md, EPIC.md, ROADMAP.md, ISSUES.md, the stories created or changed by the refinement,
and `.planning/gitlab-tickets.json` if the sync changed it. The type `docs` triggers no release.

When the epic is now complete, offer to tag the release (`git tag`) if the project tags its releases.
</step>

<step name="report">
```
Feature F0X: [Complete | still at Review]

Criteria: [X]/[Y] met[, [N] left in ISSUES.md]
Stories: [N], [open ACs or "all ACs proven"]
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
- The next feature was looked at, or the user declined
</success_criteria>
