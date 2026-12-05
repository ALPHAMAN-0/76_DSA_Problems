---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down, so the reasons behind the current design are hard to recover. How should decisions be recorded so they stay next to the code and are easy to review?

## Decision Drivers

* Records must stay next to the code and change with it
* Records must show the options and trade-offs, not only the result
* The format must be plain text that renders on GitHub

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, is reviewed with the code change in the same commit (or pull request), and has a well-known structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change to the architecture comes with a new ADR in the same commit (or pull request), and the [ADR index](README.md) lists every record. A reviewer checks this with the checklist in [01-docs-as-code](../01-docs-as-code/README.md).

## Pros and Cons of the Options

### Nygard-style ADRs

* Good, because the format is short (context, decision, status, consequences).
* Bad, because it has no standard place for options that were considered (inferred).

### A wiki page outside the repository

* Good, because it is easy to edit in a browser.
* Bad, because it is not versioned with the code and can drift from it (inferred).

### No written records

* Good, because nothing needs to be maintained.
* Bad, because the reasons stay in the author's head and the choices look arbitrary to readers.

## More Information

This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`, which is no longer in the repository.

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: the commit that first adds the docs set (`7c26a26`), `docs/04-adr/`. The original reasoning was not recorded; points marked (inferred) are reconstructed. The date is the commit that first records the decision.

See the [ADR index](README.md). MADR: https://adr.github.io/madr/
