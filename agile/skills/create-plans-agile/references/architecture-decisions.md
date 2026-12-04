# Architecture decisions

The project keeps one document of architecture decisions, at the path given by `architecture_doc`
in `.planning/config.yml`. It outlives the stories: a decision made while planning or building one
story binds every later story. US-PLAN.md files hold the design of one story; this document holds
what the next stories must respect.

## Shape of the document

Start from `templates/architecture.md`. What matters:

1. **A decision table at the top**: `| # | Subject | Decision | Status |`, numbered D1, D2… and never
   renumbered. Status: ✅ Decided, 🟡 To confirm, ✅ Principle decided. The decision is one or two
   sentences in bold with a pointer to the section that holds the reasoning.
2. **One section per subject**, holding the reasoning: why this option, the alternatives rejected,
   the trade-offs accepted.
3. **Decision notes from stories**, at the end of the section they concern:
   `### Decision note: US-XXX (title, implemented)`. They record a decision a story made while
   building, with its trade-offs, so the next story finds it next to the decision it refines.
4. **Revisions in place, never erasure.** When a decision changes, keep the old text and add
   `**Revised YYYY-MM-DD**: …` with the reason, and mark the row `✅ Decided, revised YYYY-MM-DD`. When
   a decision supersedes parts of other sections, say so in the row ("supersedes §5, §6; in case of
   contradiction D27 prevails").
5. **Open questions at the end**, numbered. When one is settled, strike it through and point to
   where it was decided: `~~question~~ → settled (§9)`.
6. **A "Last update" line** under the title: date and what changed.

Write in the language of the project's planning files. In an existing document, keep its own
wording for these markers (`Note de décision — US-XXX`, `Révisé`, `✅ Acté` in a French one).

## What goes in, what does not

A decision goes in when a later story would have to respect it or would be tempted to redo it:
choice of technology, data model, contract between components, protocol, ownership of a piece of
data, a rule of the domain, a limit assumed on purpose.

It does not go in when it only matters inside one story (a file name, a local refactoring), or when
the code already says it plainly.

## Who reads and writes it

| Step | Reads | Writes |
|---|---|---|
| `/plan-us` | The decision table, open questions, and the sections the story touches (grep the subject words); not the whole document | A structural decision the user settles while planning: a new row, or a revision of a row |
| `/run-us` | The decisions listed in the plan | A decision note for a decision taken during the build (Rule 4, or a trade-off chosen in the code) |
| `code-architect` | The decisions passed to it | Nothing: it proposes, and flags any design that would break a decision |
| `code-reviewer` | The decisions passed to it | Nothing: a change that contradicts a decision is a finding |
| `/commit-us` | | Stages the document with the story when it changed |

A change to the document always gets the user's agreement first: show the row or note as it will
be written.
