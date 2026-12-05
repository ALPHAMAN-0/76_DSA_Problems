# 4. Solution strategy

The repository is kept as simple as possible. Each choice below is either recorded in an ADR or was made by the maintainer in the code.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Solve DSA problems in one language | C++17 with the standard library only | [ADR-0002](../04-adr/0002-use-cpp17-for-solutions.md) |
| Keep each solution easy to study alone | One `.cpp` file per problem, grouped in one folder per category | [ADR-0003](../04-adr/0003-standalone-solution-files-without-build-system.md) |
| Compile without a build system | Editor build task that compiles one file at a time (`.vscode/tasks.json`) | [ADR-0003](../04-adr/0003-standalone-solution-files-without-build-system.md) |
| Let a reader browse all problems | One Markdown table in `README.md` | [ADR-0004](../04-adr/0004-readme-table-as-problem-index.md) |
| Keep decisions and docs next to the code | Markdown decision records, arc42, C4 and an RTM in `docs/` | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |
| Learnability (quality goal 1) | Comments in each solution explain the steps | [§10](10-quality-requirements.md) |
| Discoverability (quality goal 2) | Index table grouped by category, with an approach note per row | [ADR-0004](../04-adr/0004-readme-table-as-problem-index.md) |
| Correctness (quality goal 3) | Reading the code and the sample inputs in some `main` functions. No automated test. | [§8](08-crosscutting-concepts.md), [§11](11-risks-and-technical-debt.md) |

## Decomposition

The system is a set of independent parts, not a layered application. The index is one file, the solutions are standalone programs, and the editor settings are two JSON files. See [C4 Level 2](../03-c4-model/02-container.md).

## Quality approach

Each solution explains its approach in comments. The README gives the approach in short notes. No automated checks exist. Correctness rests on reading the code and on the sample inputs in some `main` functions.

## Deployment approach

The repository is not deployed. Users clone it or read it on GitHub, and compile solutions locally. See [07-deployment-view.md](07-deployment-view.md).

See [09-architecture-decisions.md](09-architecture-decisions.md) for the full list of ADRs.

**Evidence:** `.vscode/tasks.json`, `.vscode/c_cpp_properties.json`, `README.md`, `Greeks For Greeks/Array/`
