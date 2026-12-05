# C4 Level 1: System Context, DSA Problems Repository

This diagram shows the repository as one box, the people who use it and the external services it links to. It is for everyone.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]<br/>Studies DSA problems and solutions"])
    maintainer(["<b>Maintainer</b><br/>[Person]<br/>Adds problems and solutions"])
    repo["<b>DSA Problems Repository</b><br/>[Software System]<br/>Index of 76 problems and C++ solutions"]
    vscode["<b>VS Code</b><br/>[External System]<br/>Editor that runs the build task"]
    gcc["<b>C++ Compiler g++-15</b><br/>[External System]<br/>Compiles one file with C++17"]
    github["<b>GitHub</b><br/>[External System]<br/>Hosts the repository and renders Markdown"]
    yt["<b>YouTube</b><br/>[External System]<br/>Video solutions, linked only"]
    lc["<b>LeetCode</b><br/>[External System]<br/>Problem statements, linked only"]

    learner -->|"Browses the index and studies solutions using<br/>[HTTPS, GitHub]"| repo
    learner -->|"Runs the build task using<br/>[VS Code]"| vscode
    maintainer -->|"Adds files and rows using<br/>[Git]"| repo
    vscode -->|"Runs the compiler on the open file using<br/>[shell command]"| gcc
    repo -->|"Is hosted and rendered by<br/>[HTTPS]"| github
    learner -->|"Watches video solutions using<br/>[HTTPS]"| yt
    learner -->|"Reads problem statements using<br/>[HTTPS]"| lc

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner,maintainer c4person
    class repo c4system
    class vscode,gcc,github,yt,lc c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Learner | Person | Not applicable | Studies the problems and runs solutions |
| Maintainer | Person | Not applicable | Adds problems, solutions and index rows |
| DSA Problems Repository | Software system | Markdown, C++17 | The index and the solutions |
| VS Code | External system | Editor | Runs the build task and shows IntelliSense (inferred from `.vscode/`) |
| C++ Compiler g++-15 | External system | GCC | Compiles one file with `-std=c++17` |
| GitHub | External system | Git hosting | Hosts the repository and shows its Markdown |
| YouTube | External system | Web video | Video solution per problem (link only) |
| LeetCode | External system | Web | Problem statement per problem (link only) |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | DSA Problems Repository | Browses the index and studies solutions | HTTPS, GitHub |
| Learner | VS Code | Runs the build task on a solution | VS Code |
| Maintainer | DSA Problems Repository | Adds files and index rows | Git |
| VS Code | C++ Compiler g++-15 | Compiles the open file | Shell command |
| DSA Problems Repository | GitHub | Is hosted and rendered | HTTPS |
| Learner | YouTube | Watches the video solution | HTTPS (in the learner's browser) |
| Learner | LeetCode | Reads the problem statement | HTTPS (in the learner's browser) |

The repository makes no request to YouTube or LeetCode. The arrows to them are the learner's browser (inferred from the README links).

**Evidence:** `README.md`, `.vscode/tasks.json`, `.vscode/c_cpp_properties.json`, `ARCHITECTURE.md`
