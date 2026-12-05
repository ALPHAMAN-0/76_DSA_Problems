# 2. Architecture constraints

## Technical constraints

| Constraint | Source | Effect |
|------------|--------|--------|
| C++17 language standard | `.vscode/tasks.json` and `.vscode/c_cpp_properties.json` | All solutions are written for C++17 |
| Compiler named g++-15 in the build task | `.vscode/tasks.json` | Single-file build uses this compiler name |
| macOS clang path for IntelliSense | `.vscode/c_cpp_properties.json` | Editor setup is tied to one Mac layout (arm64, Homebrew LLVM) |
| No package manifest or build system | `ARCHITECTURE.md` (checked: none found) | No dependencies, no project build, no test runner |
| Standard library only | Includes in the solution files (for example `vector`, `algorithm`) | No third-party libraries are used |
| No runnable application | `ARCHITECTURE.md` | Nothing runs in production |

## Organisational constraints

Not applicable: no team, schedule or budget files exist in the repository.

## Conventions

These conventions are observed in the files. They are not enforced by a tool.

- Solution file names use Title Case with spaces, for example `Greeks For Greeks/Array/Second Largest.cpp`.
- One folder per DSA category under `Greeks For Greeks/`.
- Each solution file has a function that solves the problem, with comments that explain the steps.
- Some files also have a `main` function with a hard-coded sample input.
- The README index uses one table with the columns `#`, `Video Solution`, `Category`, `Name`, `Link` and `Notes`.

## Conflicts in the repository

- `README.md` says "Programming Languaage: Python". The code is C++. No Python file exists. See [adr/0002-use-cpp17-for-solutions.md](../adr/0002-use-cpp17-for-solutions.md).
- The README title says 77 problems. The index table has 76 rows.

Related: [04-solution-strategy.md](04-solution-strategy.md), [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md).
