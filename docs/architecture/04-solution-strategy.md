# 4. Solution strategy

The repository is kept as simple as possible. Each choice below has an ADR.

| Area | Choice | Why (observed or inferred) | ADR |
|------|--------|----------------------------|-----|
| Language | C++17 | Only language in the code. Set in the editor config. | [ADR-0002](../adr/0002-use-cpp17-for-solutions.md) |
| Layout | One `.cpp` file per problem, grouped in one folder per category | Matches the file list. Keeps each solution self-contained (inferred). | [ADR-0003](../adr/0003-standalone-solution-files-without-build-system.md) |
| Build | No build system. Editor build task compiles one file at a time | No manifest or Makefile found. | [ADR-0003](../adr/0003-standalone-solution-files-without-build-system.md) |
| Index | Markdown table in `README.md` | One place to browse all problems on GitHub. | [ADR-0004](../adr/0004-readme-table-as-problem-index.md) |
| Diagrams and docs | arc42 with Mermaid, ADRs, RTM | Docs-as-code set for the repository. | [ADR-0001](../adr/0001-record-architecture-decisions.md) |

## Quality approach

Each solution explains its approach in comments. The README gives the approach in short
notes. No automated checks exist. Correctness rests on reading the code and on the
sample inputs in some `main` functions.

See [09-architecture-decisions.md](09-architecture-decisions.md) for the full list of ADRs.
