---
name: commit-us
description: Commit a completed user story with proper Angular Conventional Commits git message format. Use when the user wants to commit a story, save story progress to git, or create a structured commit for a user story. Triggers on "commit story", "save story", or after testing a story.
argument-hint: <story-path>
disable-model-invocation: true
allowed-tools:
  - Read
  - Bash
  - Glob
---

Commit the user story at $ARGUMENTS with a properly formatted git message.

<objective>
Create a well-structured git commit for a completed user story.
Ensures story changes are committed with proper format and traceability.
</objective>

<process>

**1. Locate story files:**

Determine if path is story, plan, or summary:
```bash
# Check what was provided and find related files
ls -la $(dirname $ARGUMENTS)/
```

Find the summary file (contains what was actually implemented):
```bash
# If summary provided directly
cat $ARGUMENTS

# If story or plan provided, find summary
ls $(dirname $ARGUMENTS)/US-*-SUMMARY.md 2>/dev/null
```

If no summary exists:
```
No summary found for this story. Cannot commit without a completed story.
Run /run-us to implement the story first, then retry /commit-us.
```
Stop execution and report the error.

**2. Parse story information:**

From the summary, extract:
- Story ID (US-XXX)
- Story title
- User story format (As a/I want/So that)
- Acceptance criteria and their status
- Files created/modified
- Deviations (if any)

**Determine commit type** (Angular Conventional Commits for semantic-release):

| Type | When to use |
|------|-------------|
| `feat` | New feature or capability (triggers **minor** release) |
| `fix` | Bug fix (triggers **patch** release) |
| `refactor` | Code restructuring, no behavior change (no release) |
| `perf` | Performance improvement (triggers **patch** release) |
| `test` | Adding or updating tests only (no release) |
| `docs` | Documentation only (no release) |
| `style` | Formatting, whitespace, no code change (no release) |
| `build` | Build system or dependencies (no release) |
| `ci` | CI configuration (no release) |
| `chore` | Maintenance, no production code change (no release) |

**Scope:** the story ID, e.g. `feat(US-042): ...`. Use the type that fits the commit: `feat` for the story's code, `docs` for planning files committed on their own.

If the story introduces a breaking change, add `!` after the scope: `feat(US-042)!: remove legacy login`

**3. Check git status:**
```bash
git status --porcelain
```

If no changes staged or unstaged:
```
No changes to commit for this story.
The story may have already been committed.

Check: git log --oneline -5
```

**4. Stage relevant files:**
```bash
# Planning files of this story, and the tracking files it updated
git add <story-dir>/ <feature-dir>/FEATURE.md <epic-dir>/EPIC.md
git add .planning/ROADMAP.md .planning/ISSUES.md   # only those that exist and changed
git add .planning/config.yml .planning/gitlab-tickets.json   # only if they exist and changed
git add "<architecture_doc>"   # from .planning/config.yml, only if it changed

# Source and test files: those listed in the summary's "Files Created/Modified",
# plus the test files written by /test-us (check `git status --porcelain` for them)
```

Leave out other stories' files, QA-REPORT.md and `.continue-here.md`. If `git status` shows other changes you cannot attribute to this story, list them and ask before staging.

```bash
git status --short
```

Present staged changes:
```
Files to be committed:

Planning:
- .planning/EXX-name/FXX-name/US-XXX-name/US-XXX-SUMMARY.md
- .planning/EXX-name/FXX-name/US-XXX-name/US-XXX-PLAN.md (if exists)
- .planning/EXX-name/FXX-name/FEATURE.md (updated)
- .planning/EXX-name/EPIC.md (if updated)

Source:
- [files from summary]

Tests:
- [test files]
```

Proceed to create the commit.

**5. Create commit:**

Format: `<type>(US-XXX): <subject>` (Angular Conventional Commits, story ID as scope)

```bash
git commit -m "$(cat <<'EOF'
<type>(US-XXX): <short description, max 72 chars>

[Story title]
As a [user type], I want [capability] so that [benefit]

Acceptance Criteria:
- [x] AC1: [brief description]
- [x] AC2: [brief description]
- [x] AC3: [brief description]

[BREAKING CHANGE: <description> — only if applicable]
EOF
)"
```

Rules:
- Subject line: short description of what the story delivers, in the project's language, no period, max 72 chars
- Body: blank line after subject, wrap at 100 chars
- `BREAKING CHANGE:` footer triggers **major** release — use only when API/behavior changes break consumers
- Scope is the story ID (`US-XXX`)

**6. Confirm commit:**
```bash
git log -1 --oneline
```

**6b. Tracker sync:**

If `.planning/config.yml` sets `tracker_sync`, run it for the story's epic (confirm the command with the user first, unless already confirmed in this conversation) (the story becomes In progress with its first commit) and keep its one-line result for the report. If it fails, say so and go on. If the sync changed `.planning/gitlab-tickets.json` (new tickets), tell the user it must be committed with the next story.

**7. Report success:**
```
════════════════════════════════════════
STORY COMMITTED: US-XXX
════════════════════════════════════════

Commit: [hash]
Story: [title]

Files committed: [N]
Branch: [current branch]

Push with: git push
[With tracker_sync: Tracker: [one-line result]
After opening the merge request, rerun: [tracker_sync command] (the story goes In review)]

Next story: start it in a fresh session to keep the context small
(everything is in the files): /clear, then /plan-us [next story path]
════════════════════════════════════════
```

</process>

<success_criteria>
- Story summary located and parsed
- Commit type correctly determined (feat/fix/refactor/etc.)
- Scope is the story ID
- Subject line: max 72 chars, no period
- Body includes story reference and acceptance criteria
- BREAKING CHANGE footer only when warranted
- Commit message passes semantic-release Angular preset validation
- Commit hash reported
</success_criteria>
