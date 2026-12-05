# 1. Introduction and goals

The repository is a practice collection for data structures and algorithms (DSA). It is meant to help a programmer learn DSA pattern questions. Each entry in the problem index points to a video solution and a LeetCode problem, with a short approach note.

## Requirements overview

- A Markdown index of 76 problems in `README.md`, in 10 categories: Arrays (10), Binary (5), Dynamic Programming (11), Graph (8), Heap (3), Interval (5), Linked List (6), Matrix (4), String (10) and Tree (14).
- A video solution and a LeetCode link for each index row, with an approach note.
- C++17 solutions for 10 Array problems, in `Greeks For Greeks/Array/`. Each file is a standalone program or function.
- Editor settings for VS Code in `.vscode/`: a build task that compiles one file, and IntelliSense settings.

The full list of requirements, with IDs, is in the [RTM](../05-rtm/README.md). The README title says 77 problems, but the index table has 76 rows. See [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md).

## Quality goals

| Priority | Quality goal (ISO 25010) | Motivation | Requirement |
|----------|--------------------------|------------|-------------|
| 1 | Usability: learnability | A reader can follow each solution from its comments (inferred: the purpose of a practice collection) | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 2 | Usability: discoverability | A reader can find a problem and its approach quickly (the README is one table) | FR-01, FR-03 ([RTM](../05-rtm/README.md#functional-requirements)) |
| 3 | Functional correctness | Each solution gives the right answer for valid input (inferred: the goal of a practice collection) | NFR-03, NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 4 | Maintainability: consistency | Files and folders follow one naming pattern (observed in `Greeks For Greeks/Array/`) | None in the RTM. See [10-quality-requirements.md](10-quality-requirements.md), QS-05. |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Maintainer | Keeps the collection, adds problems and index rows (inferred from the commit history) |
| Learner | Studies DSA patterns from the index and the solution files |
| Reviewer | Checks that the docs match the code |

Details of the quality goals are in [10-quality-requirements.md](10-quality-requirements.md).

**Evidence:** `README.md`, `Greeks For Greeks/Array/`, `.vscode/tasks.json`, `ARCHITECTURE.md`
