# ADR-0002: Use C++17 for solutions

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
All ten solution files in `Greeks For Greeks/Array/` are C++ and use `std::vector` and the standard algorithms. The editor settings in `.vscode/tasks.json` and `.vscode/c_cpp_properties.json` both name C++17. The README still says "Programming Languaage: Python", but no Python file exists. The README and the code disagree. This ADR follows the code.

## Decision
We write every solution in C++17, using only the standard library.

## Alternatives Considered
### Alternative 1: Python
- **Pros**: The README names it. Short code for many problems.
- **Cons**: No Python file exists in the repository.
- **Why not**: (inferred) The code was written in C++. The README line looks out of date.

### Alternative 2: C++ with a newer or older standard
- **Pros**: Newer standards add features. Older ones match more compilers.
- **Cons**: The build task and IntelliSense config fix C++17 in two places.
- **Why not**: (inferred) C++17 is set in both editor files. No reason for another standard is recorded.

## Consequences
### Positive
- All solutions share one language and one standard.
- Editor settings are simple to check.

### Negative
- The README must be corrected to say C++. Until then, readers see a conflict.

### Risks
- The C++17 setting is tied to a named compiler (see ADR-0003 and risk R-07 in [11-risks-and-technical-debt.md](../architecture/11-risks-and-technical-debt.md)).
