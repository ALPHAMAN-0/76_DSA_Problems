---
status: accepted
date: 2026-02-06
decision-makers: project maintainers
---

# Standalone solution files without a build system

## Context and Problem Statement

Each problem is one `.cpp` file, and the files are grouped in one folder per category under `Greeks For Greeks/`. The repository has no package manifest, no Makefile and no CMake file. Each file can be read and compiled on its own. How should the solutions be organised and built?

## Decision Drivers

* Each solution must be readable and compilable alone
* Adding a problem should mean adding one file
* Nothing to maintain beyond the solutions

## Considered Options

* Standalone `.cpp` files, one folder per category, no build system
* CMake or Makefile project with a test target
* One library header with all solutions

## Decision Outcome

Chosen option: "Standalone `.cpp` files, no build system", because the repository is a set of independent exercises, and each file can be studied and compiled alone with the editor build task.

### Consequences

* Good, because each file can be read and built alone.
* Good, because adding a problem means adding one file.
* Bad, because no command runs all solutions.
* Bad, because no tests check the answers.
* Bad, because six of the ten files have no `main` function, so a single-file build does not give a program (see R-03 in [11-risks-and-technical-debt.md](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

No manifest, Makefile or CMake file exists at the repository root (checked by listing the files). A new build file would be a change to this decision and needs its own ADR.

## Pros and Cons of the Options

### CMake or Makefile project with a test target

* Good, because one command builds everything, and tests can run in one step.
* Bad, because there are more files to maintain, and each problem needs a target or a list entry.
* Neutral, because the repository is a set of independent exercises, so the benefit is small (inferred).

### One library header with all solutions

* Good, because there is one place to import from, and shared helpers live in one file.
* Bad, because the solutions would depend on each other, and each one would be harder to study alone.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Greeks For Greeks/Array/`, `.vscode/tasks.json`, `ARCHITECTURE.md`. Earliest git evidence: commit `2805463` (2026-02-06), which adds the solution files. The original reasoning was not recorded; points marked (inferred) are reconstructed.

See the [ADR index](README.md) and [arc42 §4](../02-arc42/04-solution-strategy.md).
