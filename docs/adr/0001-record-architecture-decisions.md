# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The practice of recording decisions starts with this documentation set, so the date is the date of the earliest evidence.

## Context
The repository has a README index and C++ solution files. It has no written record of why the layout or the tools were chosen. Choices such as the language, the file layout and the index format are visible only in the code. A reader or a new contributor cannot see the reasons or the alternatives. Short, dated records make those choices easy to review.

## Decision
We record each significant architectural decision as an ADR in `docs/adr/`, using the format in [template.md](template.md). Each file is named with a number and a short title.

## Alternatives Considered
### Alternative 1: Keep decisions in the README only
- **Pros**: One file to read. No extra folder.
- **Cons**: The README is an index of problems. Decisions would mix with problem data and get lost.
- **Why not**: (inferred) The README is already a single table of problems.

### Alternative 2: No written decisions
- **Pros**: Nothing to maintain.
- **Cons**: Reasons stay in the author's head. Choices look arbitrary to readers.
- **Why not**: (inferred) The docs-as-code rules ask for a written record of each decision.

## Consequences
### Positive
- Each decision has a number, a status and a date.
- Reviewers can see when a choice was made and why.

### Negative
- Each new decision needs a new file.

### Risks
- Backfilled ADRs describe what the code shows, not what the author intended. Mark them as backfilled, as this one is.
