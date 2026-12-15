# Git Integration Reference

## Core Principle

**Commit outcomes, not process.** The git log should read like a changelog of what shipped, not a
diary of planning activity. Commit messages follow Angular Conventional Commits, because projects
may release with semantic-release: `feat` triggers a minor release, `fix` and `perf` a patch, the
other types none.

## Commit Points

| Event | Commit | Who |
|-------|--------|-----|
| BRIEF + ROADMAP created | `docs: initialize [project] with agile structure ([N] epics)` | create-roadmap-agile workflow |
| User story completed | `feat(US-XXX): …` (or the type that fits) | `/commit-us`, which owns the format and what is staged |
| Handoff created | `chore(US-XXX): pause at task [X]/[Y]` | handoff workflow |
| EPIC.md, FEATURE.md, US-XXX.md, US-XXX-PLAN.md created | none of their own | They go with the next story commit |
| Last story of a feature completed | none of its own | The feature goes to `Review`; its tracking files go with the story commit |
| Feature reviewed | `docs(F0X): feature review` | review-feature workflow. Never `feat(F0X)`: it would trigger a release with nothing in it |

A `docs(US-XXX)` commit of planning files alone (a plan, new stories) is fine when no story commit
follows soon, for instance at the end of a session; otherwise let them ride with the next story.

## Git Check on Invocation

```bash
git rev-parse --git-dir 2>/dev/null || echo "NO_GIT_REPO"
```

If NO_GIT_REPO, ask: "No git repo found. Initialize one? (Recommended for version control)". If yes:
`git init`. `/run-us` and `/commit-us` need a repository: the review reads the diff, and the story
is delivered as a commit.

## Project Initialization

```
docs: initialize [project-name] with agile structure ([N] epics)

[One-liner from BRIEF.md]

Epics:
- E01: [epic-name]: [value proposition]
- E02: [epic-name]: [value proposition]
```

Stage `.planning/` (BRIEF.md, ROADMAP.md, the epic folders, `config.yml` if it exists) and the
architecture document if one was created.

## Story Completion

See `/commit-us`: it reads the summary, picks the type, stages the story's planning files, its
tracking files, the source and test files listed in the summary, and leaves out other stories'
files.

## Handoff

```
chore(US-XXX): pause at task [X]/[Y]

Current: [task name]
[If blocked:] Blocked: [reason]
```

The handoff is the one commit that includes `.continue-here.md`: it is the state to resume from.
Stage it with the planning files that changed; leave unfinished source code out unless the user asks
for it.

## Example Clean Git Log

```
7f2d1 feat(US-005): password reset flow
3e9c4 feat(US-004): remember me checkbox
8a1b2 fix(US-003): logout keeps the session cookie
2f4a8 feat(US-002): login form validation
1b3c5 feat(US-001): basic login with email/password
9d2e6 docs: initialize auth-app with agile structure (3 epics)
```
