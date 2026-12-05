# 3. Context and scope

## Business context

The repository is a study aid. A learner reads the problem index, watches a video
solution or opens the LeetCode problem, and studies the C++ code. The repository itself
does not track users, progress or scores.

## Technical context

```mermaid
flowchart LR
    learner["Learner"] --> repo["76 DSA Problems repository"]
    learner --> vscode["VS Code with C/C++ extension"]
    vscode --> repo
    repo --> github["GitHub hosts the repository"]
    repo -. "links only" .-> yt["YouTube video solutions"]
    repo -. "links only" .-> lc["LeetCode problem pages"]
```

The dotted lines are links in the README. The repository code makes no network calls.
The code files include no network code (observed in the solution files).

## Interfaces

| Partner | Direction | Interface |
|---------|-----------|-----------|
| Learner | In and out | Reads Markdown on GitHub, edits and runs `.cpp` files |
| VS Code | In and out | Build task in `.vscode/tasks.json`, IntelliSense config in `.vscode/c_cpp_properties.json` |
| C++ compiler (named g++-15 in the task) | Out | Compiles one `.cpp` file with the C++17 standard |
| YouTube | Link only | Video solution per problem |
| LeetCode | Link only | Problem statement per problem |

## Scope

In scope: the problem index, the Array solutions and the editor setup.

Out of scope: solutions for the other nine categories (none exist yet), automated tests, and any deployed service.
