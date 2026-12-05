---
status: accepted
date: 2026-02-06
decision-makers: project maintainers
---

# Use C++17 for solutions

## Context and Problem Statement

All ten solution files in `Greeks For Greeks/Array/` are C++ and use `std::vector` and the standard algorithms. The editor settings in `.vscode/tasks.json` and `.vscode/c_cpp_properties.json` both name C++17. The README still says "Programming Languaage: Python", but no Python file exists. Which language and standard should the solutions use?

## Decision Drivers

* One language and one standard for every solution
* Editor settings that compile the solutions without extra setup
* No third-party dependencies

## Considered Options

* C++17, standard library only
* Python (named in the README)
* C++ with a newer or older standard

## Decision Outcome

Chosen option: "C++17, standard library only", because it is the language of every solution file and the editor settings already fix it in two places.

### Consequences

* Good, because all solutions share one language and one standard.
* Good, because editor settings are simple to check.
* Bad, because the README must be corrected to say C++. Until then, readers see a conflict.

### Confirmation

`.vscode/tasks.json` passes `-std=c++17` and `.vscode/c_cpp_properties.json` sets `cppStandard` to `c++17`. No `.py` file exists in the repository. Both settings and the file list can be checked by reading.

## Pros and Cons of the Options

### Python

* Good, because the README names it, and many DSA solutions are short in Python.
* Bad, because no Python file exists in the repository.
* Bad, because the code was written in C++, so this option would mean rewriting every solution (inferred).

### C++ with a newer or older standard

* Good, because a newer standard adds features, and an older one matches more compilers.
* Bad, because the build task and IntelliSense config fix C++17 in two places, so a change touches both (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Greeks For Greeks/Array/`, `.vscode/tasks.json`, `.vscode/c_cpp_properties.json`, `README.md`. Earliest git evidence: commit `2805463` (2026-02-06), which adds the solution files and the editor settings. The original reasoning was not recorded; points marked (inferred) are reconstructed.

See the [ADR index](README.md). The related risk is R-07 in [11-risks-and-technical-debt.md](../02-arc42/11-risks-and-technical-debt.md).
