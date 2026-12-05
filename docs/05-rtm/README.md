# Requirements Traceability Matrix

Traced against commit `7c26a26` on 2026-12-06. The requirements come from two places. `README.md` states the goals of the collection, in its introduction, in its index and in its language line. The rest are inferred from the code and marked `Inferred from code`. No issue list or separate requirements document exists in the repository. Two requirements are new: NFR-05 (standard library only) and NFR-06 (the README's Python line). The IDs of the earlier rows are unchanged.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | The repository lists DSA problems grouped by category | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-readme-table-as-problem-index.md) | `README.md` | None (no automated test) | Implemented |
| FR-02 | Each index entry links to a video solution and a LeetCode problem | `README.md` | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md) | `README.md` | None (no automated test). Links are not checked. | Implemented |
| FR-03 | Each index entry has a short approach note | `README.md` | [§4](../02-arc42/04-solution-strategy.md) | `README.md` | None (no automated test) | Implemented |
| FR-04 | Array problems have C++ solutions | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [ADR-0002](../04-adr/0002-use-cpp17-for-solutions.md) | `Greeks For Greeks/Array/` | None (no automated test) | Implemented |
| FR-05 | Solutions are grouped in one folder per category | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-standalone-solution-files-without-build-system.md) | `Greeks For Greeks/Array/` | None (no automated test). Only the Array folder exists. | Partial |
| FR-06 | Every indexed problem has a solution file | `README.md` | [§3](../02-arc42/03-context-and-scope.md), [§11](../02-arc42/11-risks-and-technical-debt.md) | None (10 solution files exist for 76 index rows) | None (no automated test) | Not implemented |
| FR-07 | A solution can be compiled and run from the editor with one command | `.vscode/tasks.json` | [§7](../02-arc42/07-deployment-view.md), [§6](../02-arc42/06-runtime-view.md) | `.vscode/tasks.json`, `Greeks For Greeks/Array/Rotate An array.cpp` | None (no automated test). 6 of 10 Array files have no main function. | Partial |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Each solution explains its approach in comments | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [§10](../02-arc42/10-quality-requirements.md) | `Greeks For Greeks/Array/Boyer-MooreVoting Algorithm.cpp`, `Greeks For Greeks/Array/Kadane's Algorithm.cpp` | None (no automated test) | Implemented |
| NFR-02 | The editor uses the C++17 standard | `.vscode/tasks.json`, `.vscode/c_cpp_properties.json` | [ADR-0002](../04-adr/0002-use-cpp17-for-solutions.md), [§2](../02-arc42/02-architecture-constraints.md) | `.vscode/tasks.json`, `.vscode/c_cpp_properties.json` | None (no automated test). Not compiled in this review. | Unverified |
| NFR-03 | Solutions handle edge cases (empty input, very negative values) | Inferred from code | [§10](../02-arc42/10-quality-requirements.md), [§11](../02-arc42/11-risks-and-technical-debt.md) | `Greeks For Greeks/Array/Second Largest.cpp`, `Greeks For Greeks/Array/Rotate An array.cpp` | None (no automated test). See risks R-01 and R-02. | Partial |
| NFR-04 | Solutions are checked by automated tests | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [§11](../02-arc42/11-risks-and-technical-debt.md) | None | None (no automated test) | Not implemented |
| NFR-05 | Solutions use only the C++ standard library (no third-party code) | Inferred from code | [ADR-0002](../04-adr/0002-use-cpp17-for-solutions.md), [§2](../02-arc42/02-architecture-constraints.md) | `Greeks For Greeks/Array/` | None (no automated test). Two files include a GCC-only header (R-09). | Implemented |
| NFR-06 | The solutions are written in Python, as the README states | `README.md` | [ADR-0002](../04-adr/0002-use-cpp17-for-solutions.md), [§2](../02-arc42/02-architecture-constraints.md) | None (no Python file exists) | None (no automated test) | Not implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 13 (7 FR, 6 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 6 / 3 / 3 / 1 / 0 |

## Gaps

Requirements without tests:

- All 13 requirements. No test file or test runner exists.

Documented features missing from the code:

- FR-06: at most 10 of the 76 index rows can have a solution file, since only 10 files exist. Of the 10 Array index rows, at most two match a file by topic (inferred from names). The other nine categories have no folder.
- FR-05: only the Array folder exists.
- NFR-06: the README says Python, but the code is C++ and no Python file exists. ADR-0002 follows the code. The README line is the error to fix.

Other gaps:

- FR-07: six Array files have no `main` function, so the single-file build does not give a program (inferred from C++ linking rules).
- NFR-03: `Second Largest.cpp` returns -1 for some inputs below -1 (and for duplicated largest values), and `Rotate An array.cpp` divides by zero on empty input.
- NFR-05: `Rotate An array.cpp` and `Second Largest.cpp` include the GCC-only header bits/stdc++.h, which is not portable to every toolchain (inferred for libc++).
- FR-02: the links are not checked by any tool. The index has 76 rows, and all 76 have a YouTube link and a LeetCode link (checked by reading).
- The README title says 77 problems. The table has 76 rows.
