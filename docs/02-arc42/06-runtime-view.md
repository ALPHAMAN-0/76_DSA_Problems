# 6. Runtime view

The repository has no server and no background process. The runtime scenarios below are the three ways people use it.

## Scenario 1: learner compiles and runs one solution

The build task in `.vscode/tasks.json` compiles the open file with `-std=c++17`. The output is written next to the source file, with the same base name and no extension.

```mermaid
sequenceDiagram
    participant L as Learner
    participant V as VS Code
    participant C as C++ compiler
    participant S as Solution file
    L->>V: Open solution file and run the build task
    V->>C: Compile the file with the C++17 standard
    C->>S: Read source code
    C-->>V: Executable written next to the source
    L->>V: Run the executable
```

Note: four of the ten Array files have a `main` function. The other six have no `main`, so a single-file build of them cannot produce a program (inferred from C++ linking rules). See [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md), R-03.

## Scenario 2: learner finds a problem in the index

```mermaid
sequenceDiagram
    participant L as Learner
    participant R as Problem index
    participant Y as YouTube
    participant LC as LeetCode
    L->>R: Browse by category
    R-->>L: Name, approach note and links for each problem
    L->>Y: Open the video solution
    L->>LC: Open the problem statement
```

The repository does not call YouTube or LeetCode. The learner's browser does.

## Scenario 3: maintainer adds an Array solution

This follows the steps in `ARCHITECTURE.md`.

```mermaid
sequenceDiagram
    participant M as Maintainer
    participant F as Array folder
    participant R as Problem index
    M->>F: Add a .cpp file named after the problem in Title Case
    M->>R: Add a row with video, category, name, link and notes
```

Other categories have no folder yet. A new category needs a new folder under `Greeks For Greeks/`.

Related: [05-building-block-view.md](05-building-block-view.md), [07-deployment-view.md](07-deployment-view.md).

**Evidence:** `.vscode/tasks.json`, `ARCHITECTURE.md`, `README.md`, `Greeks For Greeks/Array/`
