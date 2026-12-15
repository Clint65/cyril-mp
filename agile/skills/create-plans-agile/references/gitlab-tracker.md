# Planning reported to GitLab

How the planning in `.planning/` is reported to GitLab tickets, so a project can get the same sync
script: these are the rules the script implements. The first implementation is
`tools/planning-gitlab/report.py` in the databox-things repository (Python 3, standard library only,
about 1,300 lines); copy it when you can reach it and change only its constants.

## Principles

- **`.planning/` is the reference; GitLab is a copy.** Change a file, then rerun the script. Never
  fix a ticket by hand: the next run overwrites it.
- **Idempotent.** The script can run any number of times. A JSON file in `.planning/`
  (`gitlab-tickets.json`, committed) maps each planning ID (`E14`, `E14/F03`, `US-277`) to its
  ticket (`id`, `iid`, `url`). When an entry is missing, look for a ticket with the same title
  before creating one. List the group's Epics and the project's Issues once per run: GitLab limits
  searches to about thirty a minute.
- **Never deletes a ticket**, and never removes a label it does not manage.
- **Talks to GitLab through `glab api graphql`**, the JSON body on standard input. `glab` holds the
  token; the script never reads or writes one. Retry on rate limits and 5xx, waiting
  `retry_after_seconds` when GitLab gives it.
- **Command line:** choose epics (repeatable) or all of them; a dry-run flag shows what would be
  done without writing; another also shows the texts. In databox-things: `--epopee EXX`, `--tout`,
  `--a-blanc`, `--descriptions`. Output: one line per ticket (`created`,
  `updated` with the changed fields, `unchanged`), and lines starting with `!` for what it could
  not read.
- **Comments and messages in the project's language**, written for someone new to the code.

## Parameters of a project

Kept as constants at the top of the script. Ask for them when setting up a project; the right-hand
column is only the example of databox-things.

| Parameter | Example (databox-things) |
|---|---|
| Group that holds the Epics | `4cad-group/rd-4cad/data-platform/iot` |
| Project that holds the Issues | `…/iot/databox-things` |
| Parent Epic of the epics (optional) | Epic #34 of `data-platform`, as a `gid://gitlab/WorkItem/…` |
| Integration branch (links, and "merged" test) | `dev` |
| Epic color | `#ff7300` (4CAD orange) |
| Milestone for started epics / for the others | `Release 3.0.0` / `Release 3.1.0`, with their gids |
| Start date of the head epic (fallback) | `2026-10-01` |
| Issue statuses (STATUS widget) and their gids | Backlog, Ready, In progress, In review, Done |
| Work item type gids | Epic `WorkItems::Type/8`, Issue `WorkItems::Type/1` (gitlab.com) |
| Commit types → labels | `feat`→`type::feature`, `fix`→`type::fix`, `docs`, `ci`, `build`, `test`, `refactor`, `perf`, `chore` |
| Special cases | stories without a file, stories closed without a SUMMARY, each with the user's decision |

## Mapping

| Planning | Ticket | Where | Parent |
|---|---|---|---|
| Epic `EXX` (`EPIC.md`) | Epic `EXX — title`, colored | the group | the parent Epic, if any |
| Feature `FXX` (`FEATURE.md`) | Epic `EXX/FXX — title`, colored | the group | its epic's Epic |
| Story `US-XXX` (`US-XXX.md`) | Issue `US-XXX — title` | the project | its feature's Epic |

## Content

- **Description**: a first line saying the ticket is a copy of the planning, with a link to the
  file (to the story's folder for a story) on the integration branch, and the command that updates
  it. Then: value proposition and metrics (epic), description and criteria (feature), narrative and
  acceptance criteria (story).
- **Narrative in the project's language.** In French: "**En tant que** … / **je veux** … / **de
  sorte que** …", with elision ("En tant qu'intégrateur", "de sorte qu'il"). "So that" is a clause
  with a subject ("je peux…"), hence "de sorte que" rather than "afin de".
- **Weight** of an Issue: the story's `points:`.
- **Type label** of an Issue, from the commits `type(US-XXX): …` on all branches: `feat` if any, else
  `fix` if any, else the most frequent type. No commit, no label. Create missing labels in the group.

## State and status

- **A story is closed when its merge request is merged**, not when its SUMMARY is written: the
  SUMMARY must be on `origin/<integration branch>` (`git ls-tree` on that ref). Run `git fetch` first.
- **A feature or an epic is closed** when its `**Status:**` line says so (✅, Complete, Done, or the
  project's word), unless it starts with 🚧 (in progress or reopened), **and** all its stories are
  closed by the merge rule above. A feature waits at `Review` after its last story, and the feature
  review sets it Complete, possibly before the last merge request is merged: without this second
  condition the Epic would close first. A story
  marked deferred in its feature's table (Deferred, Différée…) does not hold its feature open: it
  stays an open Issue in the backlog.
- **Issue status**, first match wins: closed → Done; an open merge request whose source branch
  carries `US-XXX` (extract the IDs from the branch name, so US-27 never matches US-277) → In review;
  a commit carrying `US-XXX` → In progress; a `US-XXX-PLAN.md` → Ready; otherwise → Backlog.
- When the state changes too (closing, reopening), send the state first, then the status: GitLab
  resets the status on closing.

## Dates and milestones

- **Story**: start = first commit carrying its ID; without commit, the day of the first commit that
  added its folder to `.planning/`. End = `*Completed:*` of the SUMMARY, else the last commit. An
  open story has no due date, so it never looks late.
- **An Epic is started** when one of its stories has a commit carrying its ID or is closed (the date
  a story appeared in `.planning/` is not enough, or every Epic would be started).
- **Epic milestone**: the "started" milestone if started or closed, the "upcoming" one otherwise.
  Read the milestones' dates from GitLab at each run: when a milestone moves, the Epics follow.
- **Epic dates** (fixed, `isFixed`):
  - closed: its real dates, smallest start and largest end of its children (else `Created:` and the
    date of its status line); without a start, its oldest child's, else the head epic's, with a `!`;
  - open and started: its real start, and the end of its milestone as due date;
  - not started: its milestone's dates.
- The script does not set milestones on Issues.

## When it runs

See references/project-config.md: at each change of state of a story (created, planned, first
commit, merge request opened, merged), for the story's epic.
