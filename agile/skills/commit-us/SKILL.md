---
name: commit-us
description: Commit a completed user story with proper Angular Conventional Commits git message format, on the branch the project's rules ask for. Use when the user asks to commit a user story finished by /run-us (a US-XXX-SUMMARY.md with uncommitted changes), including when they pick the commit option of /run-us's menu or say "commit" right after it. Triggers on "commit story", "commit US-XXX", "save story". Not for commits unrelated to a user story. It pushes and opens the merge request only when the user asked for it (option 2 of /run-us's menu, "commit and push", "commit, push and MR").
argument-hint: <story-path>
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

No path given (Claude launched this after "commit" or a menu choice): take the story whose summary shows in `git status --porcelain` (a new or changed `US-*-SUMMARY.md`). None, or several: ask which story.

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

**3b. Branch:**

Read the `**Branch:**` line of the feature's `FEATURE.md` (set by `/plan-us` at the start of the feature), then the project's branch rules: `CONTRIBUTING.md`, `CLAUDE.md`, or the guide they point to (`grep -n -i "branch\|branche" CONTRIBUTING.md CLAUDE.md 2>/dev/null`). The FEATURE.md line wins: it is the user's choice for this feature.
- `**Branch:** <name> (whole feature)`: commit on that branch. On the integration branch (`dev`, `main`): `git switch <name>` if it exists, otherwise `git switch -c <name>`; the changes come along.
- `**Branch:** per story`, or no line and rules that ask for a branch per story (for example `feature/US-XXX-short-subject` from `dev`), and the current branch is the integration branch: create the story's branch from here with `git switch -c`, named as the rules say, the subject taken from the story's folder name. The changes come along.
- The current branch is already the right one, or neither FEATURE.md nor the rules say anything about branches: commit on the current branch.
- The current branch does not match (another story's branch, another feature's): stop and ask.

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

Planning files that are not this story's (other stories created meanwhile, a feature review or retro, ISSUES.md entries, a CLAUDE.md or architecture note from a retro) and the project's own tooling (a planning script, CONTRIBUTING.md) may wait for this story. Never mix them into the story's commit:
- The project's rules say planning goes with the next merge request: commit them after the story, on the same branch, without asking, in one commit per kind: `docs(planning): <what they are>` for planning files, `chore(<area>): <what changed>` for tooling. Writing that rule is the user's agreement; asking each time would only interrupt them. List these commits in the report.
- No such rule: list them to the user, and commit them as above only with their agreement.
- A change that is neither planning nor tooling, and not this story's, follows the rule above: ask before staging it.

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

If `.planning/config.yml` sets `tracker_sync`, run it for the story's epic (the story becomes In progress with its first commit) and keep its one-line result for the report. If it fails, say so and go on. If the sync changed `.planning/gitlab-tickets.json` (new tickets), tell the user it must be committed with the next story.

**6c. Push and merge request (only when the user asked for them):** the user chose "commit, push and open the merge request" (option 2 of `/run-us`'s menu) or said so in their own words. A rule in a memory or a project file is not that request: without it, stop after the commit and give the push command in the report.
- `git push -u origin <branch>` (or `git push` when the branch already has an upstream).
- Branch per story: open the merge request towards the integration branch the project's rules name (`dev`, `main`), with the forge's CLI: `glab mr create --source-branch <branch> --target-branch <integration> --title "<commit subject>" --description "<story title and its ACs>" --yes` for GitLab, `gh pr create --base <integration> --title … --body …` for GitHub. If a merge request already exists for the branch, give its link instead. Without the CLI, or if it fails, give the link the push printed.
- Branch for the feature: one merge request for the whole feature, a draft until the feature review. No merge request yet for the branch: `glab mr create --draft --source-branch <branch> --target-branch <integration> --title "<type>(F0X): <feature name>" --description "<the feature's description, then one line per story: US-XXX title, done or to do>" --yes` (`gh pr create --draft …` for GitHub). One exists: refresh the story lines of its description (`glab mr update <branch> --state opened --description-file -`, `gh pr edit --body-file -`) and give its link. The review of the feature (`/create-plans-agile review F0X`) makes it ready.
- With `tracker_sync`, run it again: the story goes In review (with a branch for the feature, only if the sync recognises the stories of a merge request from its description, not only from its branch name; otherwise they stay In progress until the merge).
- Never merge: the user merges once the pipeline is green.

**7. Report success:**
```
════════════════════════════════════════
STORY COMMITTED: US-XXX
════════════════════════════════════════

Commit: [hash]
Story: [title]

Files committed: [N]
Branch: [current branch]
[Also committed: [hash] docs(planning): … / [hash] chore(…): …, when planning or tooling went with the story]

[Pushed: no → Push with: git push [-u origin <branch>, when the branch is new]
 Pushed: yes → Merge request: [link] (merge it once the pipeline is green)
 Branch for the feature: Merge request: [link] (draft, made ready at the feature review)]
[With tracker_sync: Tracker: [one-line result]
 Not pushed: after opening the merge request, rerun: [tracker_sync command] (the story goes In review)]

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
- Committed on the branch the project's rules ask for, never pushed
- Pushed and merge request opened only when the user asked for it, never merged
- Commit hash reported
</success_criteria>
