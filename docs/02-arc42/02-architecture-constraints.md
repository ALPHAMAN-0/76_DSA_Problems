# 2. Architecture constraints

The constraints below limit how solutions and editor settings are written. They come from the files named in each row.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| C++17 language standard | `.vscode/tasks.json` passes `-std=c++17`. `.vscode/c_cpp_properties.json` sets `cppStandard` to `c++17`. |
| Compiler named `g++-15` in the build task | `.vscode/tasks.json` runs the command `g++-15`. |
| macOS clang path for IntelliSense | `.vscode/c_cpp_properties.json` points `compilerPath` at a Homebrew LLVM `clang++` and uses `macos-clang-arm64` mode. The editor setup is tied to one Mac layout. |
| No package manifest or build system | No `package.json`, `go.mod`, `pyproject.toml`, `Cargo.toml`, Makefile or CMake file exists (checked by listing the repository). See [ADR-0003](../04-adr/0003-standalone-solution-files-without-build-system.md). |
| Standard library only | The solution files include standard headers such as `iostream`, `vector`, `algorithm` and `limits.h`. Two files include bits/stdc++.h, which is a GCC/libstdc++ header (see [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md), R-09). |
| No runnable application | No `main` entry point is shared by the solutions. Four files have their own `main` with sample input (see [05-building-block-view.md](05-building-block-view.md)). |

## Organisational constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| No licence file | The repository has no `LICENSE` file (inferred from the file list). Reuse terms are not stated. |
| No team, schedule or budget | Not applicable: none stated in the repository. |

## Conventions

These conventions are observed in the files. No tool enforces them.

- Solution file names use Title Case with spaces, for example `Greeks For Greeks/Array/Second Largest.cpp`. Two names contain typos (`smallest missing possitive number.cpp`, `Stock by and Sell max on transaction.cpp`). They are kept, because renaming would break links.
- One folder per DSA category under `Greeks For Greeks/`. Only `Array` exists.
- Each solution has one function that solves the problem, with comments that explain the steps.
- Some files also have a `main` function with a hard-coded sample input.
- Files use `using namespace std;`.
- The README index uses one table with the columns `#`, `Video Solution`, `Category`, `Name`, `Link` and `Notes`.

## Conflicts in the repository

- `README.md` line 6 says "Programming Languaage: Python". The solution code is C++, and no Python file exists. See [ADR-0002](../04-adr/0002-use-cpp17-for-solutions.md).
- The README title and `ARCHITECTURE.md` say 77 problems. The index table has 76 rows.

Related: [04-solution-strategy.md](04-solution-strategy.md), [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md).

**Evidence:** `.vscode/tasks.json`, `.vscode/c_cpp_properties.json`, `README.md`, `ARCHITECTURE.md`, `Greeks For Greeks/Array/`
