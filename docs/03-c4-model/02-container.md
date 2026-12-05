# C4 Level 2: Container, DSA Problems Repository

This diagram zooms into the repository. It shows its three containers and the external systems they use. It is for technical people.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]"])
    maintainer(["<b>Maintainer</b><br/>[Person]"])
    subgraph boundary ["DSA Problems Repository [Software System]"]
        index[("<b>Problem Index</b><br/>[Container: Markdown table]<br/>76 problems with links and approach notes")]
        arr["<b>Array Solutions</b><br/>[Container: C++17 standalone programs]<br/>Ten solutions to Array problems"]
        cfg["<b>Editor Configuration</b><br/>[Container: VS Code JSON]<br/>Build task and IntelliSense settings"]
    end
    vscode["<b>VS Code</b><br/>[External System]"]
    gcc["<b>C++ Compiler g++-15</b><br/>[External System]"]
    github["<b>GitHub</b><br/>[External System]"]
    yt["<b>YouTube</b><br/>[External System]"]
    lc["<b>LeetCode</b><br/>[External System]"]

    learner -->|"Browses by category using<br/>[HTTPS]"| index
    learner -->|"Reads and edits solutions in<br/>[VS Code]"| arr
    maintainer -->|"Adds index rows using<br/>[Git]"| index
    maintainer -->|"Adds solution files using<br/>[Git]"| arr
    cfg -->|"Defines the build task for<br/>[VS Code task]"| arr
    cfg -->|"Runs the compiler using<br/>[shell command]"| gcc
    vscode -->|"Reads the settings from<br/>[JSON]"| cfg
    github -->|"Renders the Markdown of<br/>[HTTPS]"| index
    index -. "Links each video to<br/>[Markdown link]" .-> yt
    index -. "Links each problem to<br/>[Markdown link]" .-> lc

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner,maintainer c4person
    class index,arr,cfg c4container
    class vscode,gcc,github,yt,lc c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Problem Index | Container (data store) | Markdown table in `README.md` | Lists 76 problems with category, video link, LeetCode link and approach note |
| Array Solutions | Container | C++17, standard library | Ten standalone programs, one function each, grouped in `Greeks For Greeks/Array/` |
| Editor Configuration | Container | VS Code JSON in `.vscode/` | Defines the build task (`g++-15 -std=c++17`) and IntelliSense settings |
| Learner | Person | Not applicable | Studies the problems and runs solutions |
| Maintainer | Person | Not applicable | Adds problems, solutions and index rows |
| VS Code | External system | Editor | Reads the editor configuration |
| C++ Compiler g++-15 | External system | GCC | Compiles one file |
| GitHub | External system | Git hosting | Renders the Markdown |
| YouTube, LeetCode | External systems | Web | Linked from the index, never called by the repository |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | Problem Index | Browses by category | HTTPS |
| Learner | Array Solutions | Reads and edits solutions | VS Code |
| Maintainer | Problem Index | Adds index rows | Git |
| Maintainer | Array Solutions | Adds solution files | Git |
| Editor Configuration | Array Solutions | Defines the build task for the open file | VS Code task |
| Editor Configuration | C++ Compiler g++-15 | Runs the compiler on the open file | Shell command |
| VS Code | Editor Configuration | Reads the settings | JSON |
| GitHub | Problem Index | Renders the Markdown | HTTPS |
| Problem Index | YouTube | Links each video solution (the repository does not call it) | Markdown link |
| Problem Index | LeetCode | Links each problem (the repository does not call it) | Markdown link |

**Evidence:** `README.md`, `Greeks For Greeks/Array/`, `.vscode/tasks.json`, `.vscode/c_cpp_properties.json`, `ARCHITECTURE.md`
