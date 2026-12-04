# Workflow: Complete User Story

<required_reading>
**Read these files NOW:**
1. The story's US-XXX-SUMMARY.md
2. Current FEATURE.md, EPIC.md and ROADMAP.md
</required_reading>

<purpose>
Check that a finished story is recorded everywhere, and report the progress. `/run-us` already
updates the tracking files when it writes the summary (its step 10); this workflow catches what it
missed, for instance a story finished by hand or in an older version of the skills.
</purpose>

<process>

<step name="verify_summary_exists">
```bash
ls .planning/EXX-name/FXX-name/US-XXX-name/US-XXX-SUMMARY.md
```

**If no summary exists:** the story is not done, since the summary is what marks it done. Tell the
user to run `/plan-us <story-path>` if there is no plan, then `/run-us <plan-path>`, and stop.
</step>

<step name="check_tracking">
Check, and fix what is out of date:
- FEATURE.md: the story is Complete in the story table, with its date (`*Completed:*` of the
  summary); totals are right. If every story is complete, the feature is Complete.
- EPIC.md: the feature's counts are right. If every feature is complete, the epic is Complete with
  its date.
- ROADMAP.md: the epic's progress row is right.

List what you fixed, if anything.
</step>

<step name="tracker_sync">
If `.planning/config.yml` sets `tracker_sync` and a tracking file changed, run it for this epic
(confirm the command with the user first, unless already confirmed in this conversation), and report
its result in one line (references/project-config.md).
</step>

<step name="report_status">
```
Story US-XXX is complete.

Progress:
- Feature F0X: [X]/[Y] stories ([XX]/[YY] points)
- Epic E0X: [X]/[Y] features
- Overall: [X]/[Y] stories complete

[If feature complete:] Feature F0X is now complete!
[If epic complete:] Epic E0X is now complete!

What's next?
1. Commit the story (/commit-us)
2. Plan next story
3. View overall progress
4. Done for now
```

When an epic completes, offer to tag the release (`git tag`) if the project tags its releases.
</step>

</process>

<success_criteria>
- US-SUMMARY.md exists (otherwise the workflow stopped)
- FEATURE.md, EPIC.md and ROADMAP.md agree with the summaries
- User informed of current progress
</success_criteria>
