---
status: accepted
date: 2026-01-11
decision-makers: project maintainers
---

# Keep the problem index as a README table

## Context and Problem Statement

The repository lists 76 problems. Each row has a number, a video link, a category, a name, a LeetCode link and an approach note. Readers browse on GitHub. Where should the master index live, and in what form?

## Decision Drivers

* Readers browse and search on GitHub without a build step
* One place to see every problem
* Rows are edited by hand

## Considered Options

* One Markdown table in `README.md`
* One index file per category
* A generated index from the solution folders

## Decision Outcome

Chosen option: "One Markdown table in `README.md`", because the table renders on GitHub without any tool, lists every problem in one place, and the list is short enough for one table.

### Consequences

* Good, because there is one place to browse and search on GitHub.
* Good, because there is no build step for the index.
* Bad, because rows are edited by hand, and duplicates can slip in. Row 74 repeats row 43 with the same video link.
* Bad, because the title count and the row count can disagree (the title says 77, the table has 76).
* Bad, because long rows make the table hard to read on small screens.

### Confirmation

`README.md` has one table with the columns `#`, `Video Solution`, `Category`, `Name`, `Link` and `Notes`, and `ARCHITECTURE.md` names it as the master index. A check that counts the rows against the title would confirm the table still matches (not yet written; see R-05 in [11-risks-and-technical-debt.md](../02-arc42/11-risks-and-technical-debt.md)).

## Pros and Cons of the Options

### One index file per category

* Good, because each file is smaller and stands alone.
* Bad, because there are ten files to keep in step, and a reader must open many files to see all problems.
* Neutral, because the index is short enough for one table (inferred).

### A generated index from the solution folders

* Good, because there are no manual rows, and the index always matches the files.
* Bad, because problems without a solution file would not appear. Most index rows have no solution file yet.
* Bad, because the index is meant to list problems, not only solved ones (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `README.md` (added in commit `db1b7e6`, 2026-01-11, and filled in commit `999eb2c`, same day), `ARCHITECTURE.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed.

See the [ADR index](README.md) and [arc42 §5](../02-arc42/05-building-block-view.md).
