# ADR-0004: Keep the problem index as a README table

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The repository lists 76 problems. Each row has a number, a video link, a category, a name, a LeetCode link and an approach note. `ARCHITECTURE.md` says the README table is the master problem index. Readers browse on GitHub, and the table renders there without any tool.

## Decision
We keep the master problem index as one Markdown table in `README.md`, with one row per problem and the columns `#`, `Video Solution`, `Category`, `Name`, `Link` and `Notes`.

## Alternatives Considered
### Alternative 1: One index file per category
- **Pros**: Smaller files. Each category stands alone.
- **Cons**: Ten files to keep in step. A reader must open many files to see all problems.
- **Why not**: (inferred) The index is short enough for one table.

### Alternative 2: Generated index from the solution folders
- **Pros**: No manual rows. The index always matches the files.
- **Cons**: Problems without a solution file would not appear. Most index rows have no solution file yet.
- **Why not**: (inferred) The index is meant to list problems, not only solved ones.

## Consequences
### Positive
- One place to browse and search on GitHub.
- No build step for the index.

### Negative
- Rows are edited by hand. Duplicates can slip in. Row 74 repeats row 43 with the same video link.
- The title count and the row count can disagree (the title says 77, the table has 76).

### Risks
- Long rows make the table hard to read on small screens.
