# create-plans-agile

The hub skill of the `agile-planning` plugin. **To learn how to use the plugin, read
[`../../README.md`](../../README.md)** (user guide, in French). This file is for maintainers: it maps
the files of this skill.

`SKILL.md` scans the project, shows a context-aware menu and routes to a workflow. The other skills
of the plugin (`plan-us`, `run-us`, `test-us`, `commit-us`, `qa-report`) read the references and
templates below when they need them.

## References

| File | Content |
|---|---|
| `user-story-format.md` | How to write a story and its Given/When/Then criteria |
| `story-points.md` | Estimation scale and splitting thresholds |
| `scope-estimation.md` | Quality-driven splitting of plans and stories |
| `checkpoints.md` | Checkpoint types in a plan (human verify, decision, action) |
| `verification.md` | Checks by a verifier subagent (the feature review; `/run-us` keeps its own copy) |
| `user-gates.md` | When to stop and ask the user |
| `git-integration.md` | Commit points and message formats |
| `cli-automation.md` | What Claude runs itself rather than asking the user |
| `project-config.md` | `.planning/config.yml` and when the tracker sync runs |
| `architecture-decisions.md` | Shape and use of the architecture decisions document |
| `gitlab-tracker.md` | Rules of the GitLab sync, to generate its script for a new project |

## Templates

`brief.md`, `roadmap-agile.md`, `epic.md`, `feature.md`, `user-story.md` (status lifecycle in its
frontmatter), `continue-here.md` (handoff), `architecture.md` (architecture decisions document).

## Workflows

| File | Menu entry |
|---|---|
| `create-brief.md` | Start new project |
| `create-roadmap-agile.md` | Create agile roadmap with epics |
| `create-epic.md`, `create-feature.md`, `create-user-story.md` | Define epics, features, stories |
| `complete-user-story.md` | Check that a story's tracking is consistent (`/run-us` owns it) |
| `review-feature.md` | Review feature, with its retro (offered first when a feature is at `Review`) |
| `handoff.md`, `resume.md` | Pause and resume |
| `get-guidance.md` | Get guidance on approach |
| `setup-project.md` | Project options: architecture document, GitLab sync |

## Agents

In `agile/agents/`: `code-explorer` and `code-architect` (used by `/plan-us`), `code-reviewer`
(used by `/run-us`).
