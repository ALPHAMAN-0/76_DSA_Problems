# ADR-0003: Standalone solution files without a build system

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
Each problem is one `.cpp` file. The files are grouped in one folder per category under `Greeks For Greeks/`. The repository has no package manifest, no Makefile and no CMake file. `ARCHITECTURE.md` records that none was found. The only build step is the single-file task in `.vscode/tasks.json`. Each file can be read and compiled on its own.

## Decision
We keep each solution as a standalone `.cpp` file in its category folder. We use no build system. Editors compile one file at a time.

## Alternatives Considered
### Alternative 1: CMake or Makefile project with a test target
- **Pros**: One command builds everything. Tests can run in one step.
- **Cons**: More files to maintain. Each problem needs a target or a list entry.
- **Why not**: (inferred) The repository is a set of independent exercises. No build file was added.

### Alternative 2: One library header with all solutions
- **Pros**: One place to import from. Shared helpers in one file.
- **Cons**: Solutions would depend on each other. Each one would be harder to study alone.
- **Why not**: (inferred) Each file has its own function and sample input.

## Consequences
### Positive
- Each file can be read and built alone.
- Adding a problem means adding one file.

### Negative
- No command runs all solutions.
- No tests check the answers.
- Six of the ten files have no `main` function, so a single-file build does not give a program (see risk R-03 in [11-risks-and-technical-debt.md](../architecture/11-risks-and-technical-debt.md)).

### Risks
- Without tests, a wrong solution stays unnoticed.
