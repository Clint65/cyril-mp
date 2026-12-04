# Scope Estimation & Quality-Driven Story Splitting

Small stories keep each plan, review and commit focused.

## The 2-3 Task Rule for User Stories

**Each US-PLAN.md should contain 2-3 tasks maximum.** If a story needs more, split it.

## When to Split User Stories

### Always Split If:

**1. More than 5 acceptance criteria**
- Each AC maps to at least one task, so the plan outgrows 2-3 tasks
- Split into multiple stories

**2. Story estimated at >5 points**
- 8-point stories are too large
- Split by acceptance criteria grouping
- Create US-001a, US-001b if needed

**3. Multiple technical domains**
```
Bad (1 story):
- Backend API changes
- Database schema updates
- Frontend components
- Integration tests
Total: 4 domains, 1 story -> too many tasks for one plan

Good (3 stories):
- US-001: Backend + Database (2 tasks)
- US-002: Frontend components (2 tasks)
- US-003: Integration + tests (2 tasks)
Total: 3 stories, consistent quality
```

**4. Any task with >5 file modifications**
- Split by file groups or logical units

### Consider Splitting If:

**1. Estimated >5 files modified total**

**2. Complex domains (auth, payments, data modeling)**
- These require careful thinking
- Split more aggressively

**3. Any uncertainty about approach**
- "Figure out X" phase separate from "implement X" phase
- Don't mix exploration and implementation

## Story Point Guidelines

See `references/story-points.md` for the full story point scale.

**Splitting rules:**
- If estimated >5 points, strongly consider splitting.
- If estimated >8 points, always split.

## Mapping Acceptance Criteria to Tasks

**Good pattern:**
```
AC1: User can enter email
  -> Task 1: Create email input component

AC2: User can enter password
AC3: Password shows/hides on toggle
  -> Task 2: Create password input with toggle

AC4: Login button submits form
  -> Task 3: Implement form submission
```

3 tasks, maps to 4 ACs, within budget.

**Bad pattern:**
```
AC1-AC4: All in one task
  -> Task 1: Build entire login form

Result: One massive task, too large to plan and review as one step
```

## Autonomous vs Interactive Story Plans

How `/run-us` executes each kind of plan (subagent or main context) is defined in the run-us skill.

### Autonomous Plans (No Checkpoints)
- Contains only `type="auto"` tasks
- No user interaction needed

### Interactive Plans (Has Checkpoints)
- Contains `checkpoint:human-verify` or `checkpoint:decision` tasks
- Requires user interaction
- Still 2-3 tasks

## Summary

**The principle:** Aggressive atomicity. More stories, smaller scope, consistent quality.

**Story size rules:**
- 2-3 tasks per US-PLAN
- 2-5 acceptance criteria per story
- 1-5 story points (split if >5)

**The rule:** If in doubt, split. Quality over consolidation. Always.
