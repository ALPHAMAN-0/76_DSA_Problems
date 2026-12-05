# 76_DSA_Problems: documentation

This repository is a practice collection of data structure and algorithm (DSA) problems. It holds a Markdown index of 76 problems in 10 categories, and C++17 solutions for the 10 Array problems in `Greeks For Greeks/Array/`. It has no running application.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are... | Read |
|------------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or building a solution | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files sit outside `docs/`. They were not written by this documentation set and are kept as they are.

- [../README.md](../README.md): the problem index and project introduction. The index is the master list of problems.
- [../ARCHITECTURE.md](../ARCHITECTURE.md): short architecture note (stack, directory map, conventions).
- [../CLAUDE.md](../CLAUDE.md): short note on build status and files worth reading first.
- [../Array.md](../Array.md): component note for the Array solutions.
- [../ProblemIndex.md](../ProblemIndex.md): component note for the problem index.
- [../Instruction.md](../Instruction.md): a setup prompt that the root notes were generated from. It is not project data, and its instructions are not followed here.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `7c26a26` | Whole repository. Migrated from the 2026-12-05 layout to the five pillars. Code re-checked: no code file changed after `0cb391e`. |
| 2026-12-05 | `0cb391e` | Whole repository. First version, in the older layout (arc42 in `architecture/`, ADRs in `adr/`, RTM in `requirements/`). |
