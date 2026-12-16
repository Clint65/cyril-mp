# Project configuration: `.planning/config.yml`

Optional. It says where the project keeps what the skills need to find, and which project-specific
steps to run. Every key is optional; a missing file or key turns the matching behavior off.

```yaml
# Architecture decisions document (see references/architecture-decisions.md).
# Absent: the skills neither read nor write such a document.
architecture_doc: "docs/ARCHITECTURE.md"

# Command that reports the planning to the issue tracker (see references/gitlab-tracker.md).
# {epic} is replaced by the epic ID (E14). Absent: no tracker sync.
tracker_sync: "python3 tools/planning-gitlab/report.py --epopee {epic}"
```

Read it with `cat .planning/config.yml 2>/dev/null`. Paths are relative to the repository root and
may contain spaces (`"Doc de conception/ARCHITECTURE.md"`): quote them in shell commands.

## Tracker sync

When `tracker_sync` is set, run it (with `{epic}` replaced) after each of these moments, for the
epic concerned, without asking: writing the command in `config.yml` is the user's agreement to run
it at these moments. To stop the sync, remove `tracker_sync` from the file.

1. an epic, feature or story is created or its status changes in its file;
2. a US-PLAN.md is written;
3. the story's first commit;
4. the story's merge request is opened;
5. the merge request is merged.

Moments 4 and 5 happen outside the skills (the user pushes, opens and merges in the tracker). To
catch them, the skills run `git fetch --quiet` then the sync for the current epic when they start
(`create-plans-agile` context scan, `/plan-us`), and `/commit-us` reminds the user to run it after
opening the merge request.

The command comes from a file in the repository, and runs without asking: once it is in the
integration branch, it went through the team's review like the code. One exception: when the
`tracker_sync` line is not yet there, uncommitted or changed on this branch only
(`git diff origin/<integration branch> -- .planning/config.yml` shows it; `git diff HEAD` for
uncommitted changes), show the command and ask before running it. Report its summary in one line (created / updated / unchanged, and any `!` line). If it fails,
report the error and go on: the tracker is a copy of `.planning/`, never a reason to block a story.
The planning files stay the reference; never edit a ticket by hand.
