# 11. Risks and technical debt

Each risk comes from reading the code or the README. None was run or tested.

| ID | Risk or debt | Evidence | Suggested mitigation |
|----|--------------|----------|----------------------|
| R-01 | Wrong answer when values are below -1 | `Greeks For Greeks/Array/Second Largest.cpp` starts both trackers at -1. A list such as two values below -1 returns -1 instead of the real second largest value | Use the smallest `int` value or a separate "found" flag as the start value. Add a test with negative input. |
| R-02 | Undefined behaviour on empty input | `Greeks For Greeks/Array/Rotate An array.cpp` computes `d %= n` with n = 0. `Greeks For Greeks/Array/Kadane's Algorithm.cpp` and `Greeks For Greeks/Array/Stock by and Sell max on transaction.cpp` read the first element without a check. | Add an empty-input guard at the top of each function. |
| R-03 | Some solution files cannot be built alone | Six of ten Array files have no `main` function. The build task links one file, so the link step needs a `main` (inferred). | Add a small `main` with sample input, or a shared test driver. |
| R-04 | No automated tests | No test file or test runner exists. | Add one test file per category with expected results. |
| R-05 | README is out of date | The README title says 77 problems, the table has 76 rows. Row 74 repeats "Merge K Sorted Lists" from row 43 with the same video link. The README says Python. | Correct the title, remove the duplicate row, and state C++ as the language. |
| R-06 | Most categories have no solutions | 76 index entries. Only the Array folder exists, with 10 files. Two Array files look like LeetCode problems in the index (inferred from names). | Add folders as solutions are written, or mark index rows as "no solution yet". |
| R-07 | Toolchain tied to one machine | `.vscode/tasks.json` names `g++-15`. `.vscode/c_cpp_properties.json` has a Homebrew LLVM path on Apple Silicon. | Document the required compiler. Keep the paths in a local, untracked settings file. |
| R-08 | Surprising input change | `Greeks For Greeks/Array/smallest missing possitive number.cpp` takes the vector by reference and reorders it. The function name says "missingNumber". | Document the side effect in the comment, or copy the input first. |
| R-09 | Folder name may be a misspelling (inferred) | The folder is named `Greeks For Greeks`. The name looks like a variant of a known site name. | Keep the name, or rename it and update every link at the same time. |

Related: [10-quality-requirements.md](10-quality-requirements.md), [../requirements/traceability-matrix.md](../requirements/traceability-matrix.md).
