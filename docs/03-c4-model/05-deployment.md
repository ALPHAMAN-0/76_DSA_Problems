# C4 Deployment: where the containers run

This diagram is supplementary. It shows the two places the repository runs: the developer's machine, where solutions are compiled, and GitHub, which hosts the Markdown. The repository is not deployed, so there is no production hosting.

```mermaid
flowchart TB
    subgraph dev ["Developer machine [Deployment node: local, VS Code and g++-15]"]
        gcc["<b>C++ Compiler g++-15</b><br/>[Container: GCC]<br/>Builds one file with -std=c++17"]
        arrI["<b>Array Solutions</b><br/>[Container: C++17 source]<br/>Ten standalone solution files"]
        idxL["<b>Problem Index</b><br/>[Container: Markdown]<br/>Read locally in the editor"]
    end
    subgraph gh ["GitHub [Deployment node: git hosting]"]
        idxG["<b>Problem Index</b><br/>[Container: Markdown, rendered]<br/>Same file, shown to readers"]
    end
    gcc -->|"Writes a program next to the source using<br/>[local shell]"| arrI
    idxL -->|"Committed and pushed as the same file using<br/>[Git over HTTPS]"| idxG

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class gcc,arrI,idxL,idxG c4container
    style dev fill:none,stroke:#444444
    style gh fill:none,stroke:#444444
```

Compiled programs are written next to their source file and are not published.

## Elements

| Element | Type | Where it runs | Notes |
|---------|------|---------------|-------|
| C++ Compiler g++-15 | Container (tool) | Developer machine | Named in `.vscode/tasks.json` |
| Array Solutions | Container | Developer machine | Compiled one file at a time |
| Problem Index | Container | Developer machine and GitHub | Same Markdown file in both places |
| Editor settings | Container | Developer machine | IntelliSense uses a Homebrew LLVM clang++ on Apple Silicon (`.vscode/c_cpp_properties.json`) |

**Evidence:** `.vscode/tasks.json`, `.vscode/c_cpp_properties.json`, `ARCHITECTURE.md`, `README.md`
