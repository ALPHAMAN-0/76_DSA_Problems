# Requirements traceability matrix

Last updated: 2026-12-05

## Sources and status legend

Requirements come from two places. `README.md` states the goals of the collection, in its
introduction and in the index. The rest are inferred from the code, marked `Inferred from code`.
No issue list or separate requirements document exists in the repository.

| Status | Meaning |
|--------|---------|
| Implemented | Present in the code or the repository files, as described |
| Partial | Some of it is present, or it works only for some files |
| Not implemented | Described (or needed) but missing from the code |
| Unverified | Present as configuration, but cannot be checked by reading the code |

Functional requirements are `FR-nn`. Non-functional requirements are `NFR-nn`.

## Requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | The repository lists DSA problems grouped by category | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-readme-table-as-problem-index.md) | `README.md` | None (no automated test) | Implemented |
| FR-02 | Each index entry links to a video solution and a LeetCode problem | `README.md` | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md) | `README.md` | None (no automated test). Links are not checked. | Implemented |
| FR-03 | Each index entry has a short approach note | `README.md` | [§4](../architecture/04-solution-strategy.md) | `README.md` | None (no automated test) | Implemented |
| FR-04 | Array problems have C++ solutions | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0002](../adr/0002-use-cpp17-for-solutions.md) | `Greeks For Greeks/Array/`, `Greeks For Greeks/Array/Kadane's Algorithm.cpp`, `Greeks For Greeks/Array/Second Largest.cpp` | None (no automated test) | Implemented |
| FR-05 | Solutions are grouped in one folder per category | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-standalone-solution-files-without-build-system.md) | `Greeks For Greeks/Array/` | None (no automated test) | Partial (only Array has a folder) |
| FR-06 | Every indexed problem has a solution file | `README.md` | [§3](../architecture/03-context-and-scope.md), [§11](../architecture/11-risks-and-technical-debt.md) | None (10 solution files exist for 76 index rows) | None (no automated test) | Not implemented |
| FR-07 | A solution can be compiled and run from the editor with one command | `.vscode/tasks.json` | [§7](../architecture/07-deployment-view.md), [§6](../architecture/06-runtime-view.md) | `.vscode/tasks.json`, `Greeks For Greeks/Array/Rotate An array.cpp` | None (no automated test) | Partial (6 of 10 Array files have no `main` function) |
| NFR-01 | Each solution explains its approach in comments | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [§10](../architecture/10-quality-requirements.md) | `Greeks For Greeks/Array/Boyer-MooreVoting Algorithm.cpp`, `Greeks For Greeks/Array/Kadane's Algorithm.cpp` | None (no automated test) | Implemented |
| NFR-02 | The editor uses the C++17 standard | `.vscode/tasks.json`, `.vscode/c_cpp_properties.json` | [ADR-0002](../adr/0002-use-cpp17-for-solutions.md), [§2](../architecture/02-architecture-constraints.md) | `.vscode/tasks.json`, `.vscode/c_cpp_properties.json` | None (no automated test). Not compiled in this review. | Unverified |
| NFR-03 | Solutions handle edge cases (empty input, very negative values) | Inferred from code | [§10](../architecture/10-quality-requirements.md), [§11](../architecture/11-risks-and-technical-debt.md) | `Greeks For Greeks/Array/Second Largest.cpp`, `Greeks For Greeks/Array/Rotate An array.cpp` | None (no automated test) | Partial (see risks R-01 and R-02) |
| NFR-04 | Solutions are checked by automated tests | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [§11](../architecture/11-risks-and-technical-debt.md) | None | None (no automated test) | Not implemented |

## Coverage summary

- Requirements: 11 in total, 7 functional (FR) and 4 non-functional (NFR).
- Automated tests: 0 of 11 requirements have an automated test.
- Status: 5 Implemented, 3 Partial, 2 Not implemented, 1 Unverified.

## Gaps

Requirements without tests:

- All 11 requirements. No test file or test runner exists.

Documented features missing from the code:

- FR-06: at most 10 of the 76 index rows can have a solution file, since only 10 files exist. The other nine categories have no folder.
- FR-05: only the Array folder exists.

Other gaps:

- FR-07: six Array files have no `main` function, so the single-file build does not give a program (inferred from C++ linking rules).
- NFR-03: `Second Largest.cpp` returns -1 for some inputs below -1, and `Rotate An array.cpp` divides by zero on empty input.
- The README title says 77 problems. The table has 76 rows.
