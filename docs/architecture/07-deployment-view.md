# 7. Deployment view

## How it is run

The repository is not deployed. Users clone it and open it in an editor.

```mermaid
flowchart TD
    clone["Clone or view the repository on GitHub"] --> open["Open the folder in VS Code"]
    open --> build["Run the C++ Build task on one .cpp file"]
    build --> run["Run the executable from the same folder"]
```

## Build and tools

| Item | Value | Source |
|------|-------|--------|
| Build task label | C++ Build (g++-15) | `.vscode/tasks.json` |
| Language standard | C++17 | `.vscode/tasks.json`, `.vscode/c_cpp_properties.json` |
| IntelliSense configuration | Name Mac, clang++ from a Homebrew LLVM path, macOS arm64 mode | `.vscode/c_cpp_properties.json` |
| Problem matcher | gcc output format | `.vscode/tasks.json` |

## Hosting

Hosted on GitHub as a public repository. No CI workflow, Dockerfile or hosting config exists in the repository.

## Environment variables

Not applicable: the code reads no environment variables and no configuration files exist.

## Containers and infrastructure

Not applicable: no Dockerfile, Compose file or infrastructure code exists.

Related: [06-runtime-view.md](06-runtime-view.md), [02-architecture-constraints.md](02-architecture-constraints.md).
