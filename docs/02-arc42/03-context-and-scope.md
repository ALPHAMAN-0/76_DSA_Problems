# 3. Context and scope

The repository is a study aid. It is used by people, not by other systems. Context is shown in the C4 Level 1 diagram.

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Learner | A choice of category or problem to study | The index row: name, approach note, video link and LeetCode link |
| Learner | Edits to a solution file in the editor (optional) | A compiled program when the build task runs |
| Maintainer | New solution files and new index rows | The same files, committed to the repository |

The repository does not track users, progress or scores.

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Repository on GitHub | Git and Markdown | Browser or git clone |
| Build task | Shell command `g++-15` with `-std=c++17` | VS Code task in `.vscode/tasks.json` |
| Editor settings | JSON | `.vscode/c_cpp_properties.json` |
| YouTube video solutions | Link only (Markdown hyperlink) | The repository makes no request to YouTube |
| LeetCode problem pages | Link only (Markdown hyperlink) | The repository makes no request to LeetCode |

The repository code makes no network calls. None of the solution files include network code.

## Diagram

[C4 Level 1: System Context](../03-c4-model/01-system-context.md) shows the people and external systems.

## Scope

In scope: the problem index, the Array solutions, the editor settings and the root notes.

Out of scope: solutions for the other nine categories (none exist yet), automated tests, and any deployed service.
