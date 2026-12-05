# C4 model

The C4 model shows the architecture as a set of maps at different zoom levels, like Google Maps. Each level answers a different question. The pages in this folder are the single source of the diagrams; [arc42](../02-arc42/README.md) links here instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | The system as one box, its users and the external systems it talks to | Everyone |
| 2 | [Container](02-container.md) | The parts that run or store data separately, and how they talk | Technical people |
| 3 | [Component](03-component.md) | The main parts inside one container | Developers |
| 4 | [Code](04-code.md) | Classes or entities of one component. Not applicable here. | Developers, only where it helps |
| + | [Deployment](05-deployment.md) | Where the containers run | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. Every arrow points one way and has a label: what it does, and the protocol or technology.
3. Every diagram has a heading that says its level and scope.
4. At most about 15 to 20 elements per diagram.
5. The same name is used in every level, in arc42, in the ADRs and in the RTM.
6. Only what exists. Every element and arrow is backed by code, config or the README. An arrow that is platform behaviour (for example the editor running the compiler) is marked `(inferred)`.

## Names used in every page

| Name | Kind | Element |
|------|------|---------|
| Learner | Person | Studies the problems and runs solutions |
| Maintainer | Person | Adds problems, solutions and index rows |
| DSA Problems Repository | Software system | This repository |
| Problem Index | Container (data store) | `README.md`, one Markdown table |
| Array Solutions | Container | `Greeks For Greeks/Array/`, ten standalone C++17 programs |
| Editor Configuration | Container | `.vscode/`, a build task and IntelliSense settings |
| VS Code | External system | Editor that runs the build task |
| C++ Compiler (g++-15) | External system | Compiles one file with `-std=c++17` |
| GitHub | External system | Hosts the repository and renders the Markdown |
| YouTube | External system | Video solutions, linked only |
| LeetCode | External system | Problem pages, linked only |
