# Workflow: Set up the project options

<required_reading>
**Read these files NOW:**
1. references/project-config.md
2. `.planning/config.yml`, if it exists
</required_reading>

<purpose>
Turn on, for this project, the optional behaviors kept in `.planning/config.yml`: the architecture
decisions document and the sync of the planning to GitLab. Each is independent; the user may want
one, both or none.
</purpose>

<process>

<step name="ask">
Ask which options to set up, showing the current value of each:

1. Architecture decisions document (`architecture_doc`): [current path | not set]
2. Sync of the planning to GitLab (`tracker_sync`): [current command | not set]
</step>

<step name="architecture_doc">
Read references/architecture-decisions.md.

- **The project already has such a document**: ask its path, read its decision table and check it
  has the shape the reference describes. Point out what is missing (no numbered table, no open
  questions) and offer to add it; do not rewrite the rest.
- **It has none**: propose `docs/ARCHITECTURE.md`. Create it from templates/architecture.md, and fill
  the decision table only with the decisions already made: the constraints and choices written in
  BRIEF.md (stack, hosting, storage) and those the code already shows (language, framework). Do not
  open new decisions here: each story's `/plan-us` settles the ones it needs, when it has the
  context to do so. A choice the brief leaves open goes to the open questions.

Write `architecture_doc: "<path>"` in `.planning/config.yml`.
</step>

<step name="tracker_sync">
Read references/gitlab-tracker.md.

- **The project already has a sync script**: ask its command and write it as `tracker_sync`.
- **It has none**:
  1. Check `glab auth status`. If it is not logged in, ask the user to run `! glab auth login`.
  2. Gather the parameters listed in the reference, asking for the GitLab paths and reading the IDs
     (statuses, milestones, parent Epic) with `glab api graphql`. Show them and get them confirmed.
  3. Ask whether another project already has such a script (for example
     `tools/planning-gitlab/report.py` in databox-things). If so, copy it and change only its block
     of constants and its README. Otherwise, write it from the reference.
  4. Write it to `tools/planning-gitlab/report.py`, with its `README.md`.
  5. Run it on the first epic in dry-run mode, with the texts, and show the result. Run it for real
     on that epic once the user agrees, and let them check the tickets in GitLab.
  6. Write `tracker_sync` with the command that syncs one epic, `{epic}` in place of its ID.
</step>

<step name="report">
```
Project options: .planning/config.yml
- Architecture decisions: [path | off]
- GitLab sync: [command | off]

These files go with the next commit.
```
</step>

</process>

<success_criteria>
- `.planning/config.yml` holds only the options the user chose
- The architecture document, if chosen, exists and has a decision table
- The sync script, if chosen, ran in dry-run mode and then for real on one epic, with the user's agreement
</success_criteria>
