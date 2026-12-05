# Architecture Decision Records

This folder records the significant technical decisions of the DSA problems repository in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted. New decisions get a new record. Accepted records are not rewritten. A decision that is replaced gets a new record that supersedes it. The format is in [template.md](template.md).

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-use-cpp17-for-solutions.md) | Use C++17 for solutions | accepted | 2026-02-06 |
| [0003](0003-standalone-solution-files-without-build-system.md) | Standalone solution files without a build system | accepted | 2026-02-06 |
| [0004](0004-readme-table-as-problem-index.md) | Keep the problem index as a README table | accepted | 2026-01-11 |

The records 0002 to 0004 are backfilled from the code. Their dates are the first git commit that shows each decision. The skill's date rule is applied: the earliest evidence, not the day the record was written.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and commit it with the code change (or open a pull request with the code change).
3. Set `status: accepted` when the change is merged. Add a row to this table and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
