# 76_DSA_Problems documentation

Last updated: 2026-12-05

This folder holds the documentation for the repository. It is a small collection of
data structure and algorithm (DSA) practice solutions written in C++.

## What is in this folder

| Folder or file | What it holds |
|----------------|---------------|
| [architecture/README.md](architecture/README.md) | arc42 architecture documentation, one file per section (12 sections) |
| [adr/README.md](adr/README.md) | Architecture decision records (ADRs) and the ADR template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM) linking requirements to design, code and tests |

Related notes that already sit at the repository root (not in this folder):

- [../README.md](../README.md) - the problem index and project introduction
- [../ARCHITECTURE.md](../ARCHITECTURE.md) - short architecture note (stack, directory map, conventions)
- [../CLAUDE.md](../CLAUDE.md) - short note on build status and files worth reading first

## Docs as code

These rules apply to every change in this repository.

- Docs live in the repository next to the code.
- Docs are Markdown. Diagrams are Mermaid, so they render on GitHub.
- A change to code and the docs that describe it go in the same pull request.
- A new architectural decision gets a new ADR. Never rewrite an accepted ADR. Supersede it with a new one and change the old status.
- The RTM gets a new row for every new requirement.
- Dates in ADRs come from evidence in the repository. Use `unknown` when there is no evidence.

## Where to start

- To understand the system, read [architecture/01-introduction-and-goals.md](architecture/01-introduction-and-goals.md) and then [architecture/05-building-block-view.md](architecture/05-building-block-view.md).
- To see why things are the way they are, read [adr/README.md](adr/README.md).
- To check what is required and what is built, read [requirements/traceability-matrix.md](requirements/traceability-matrix.md).
