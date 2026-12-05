# arc42 architecture documentation

Last updated: 2026-12-06

The repository is a collection of DSA problem solutions. It has no running application. It has two parts: a Markdown index of 76 problems in `README.md`, and C++ solution files under `Greeks For Greeks/`. Only one category folder, `Greeks For Greeks/Array/`, holds solution files today. The files follow the arc42 template, one file per section.

## Sections

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | A practice collection for DSA. Learnability, discoverability, correctness and consistency are the goals. |
| 2 | [Architecture constraints](02-architecture-constraints.md) | C++17, the `g++-15` build task, no build system, and no licence file. |
| 3 | [Context and scope](03-context-and-scope.md) | A learner and a maintainer use the repository. It links to YouTube and LeetCode and makes no network calls. |
| 4 | [Solution strategy](04-solution-strategy.md) | One language, standalone files, no build system, one README table as the index. |
| 5 | [Building block view](05-building-block-view.md) | Problem index, category folders, Array solutions, editor settings and root notes. |
| 6 | [Runtime view](06-runtime-view.md) | Compile and run one file, look up a problem, and add a solution. |
| 7 | [Deployment view](07-deployment-view.md) | Not deployed. Users clone the repository and build one file in VS Code. |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Testing, configuration and in-place mutation. No authentication, persistence or logging. |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Four ADRs: the record format, C++17, standalone files and the README table. |
| 10 | [Quality requirements](10-quality-requirements.md) | Six quality scenarios, read by hand. None is automated. |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Wrong edge-case answers, undefined behaviour on empty input, missing tests and out-of-date README facts. |
| 12 | [Glossary](12-glossary.md) | Terms used in the index, the solutions and these docs. |

## Quick tour

Read §1, §3, §4 and §5 for a ten-minute overview. Then open the [C4 Level 2 container diagram](../03-c4-model/02-container.md).

Decision records are in [../04-adr/README.md](../04-adr/README.md). Requirements are in the [RTM](../05-rtm/README.md).
