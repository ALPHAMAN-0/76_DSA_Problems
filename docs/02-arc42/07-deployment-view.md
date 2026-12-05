# 7. Deployment view

The repository is not deployed. Users clone it, or read it on GitHub, and compile solutions on their own machine. The deployment diagram is in [C4 deployment](../03-c4-model/05-deployment.md).

## How it is run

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
| Command | `g++-15 -std=c++17 <file> -o <folder>/<name>` (the file, folder and name come from the open file) | `.vscode/tasks.json` |
| Language standard | C++17 | `.vscode/tasks.json`, `.vscode/c_cpp_properties.json` |
| IntelliSense configuration | Name Mac, clang++ from a Homebrew LLVM path, macOS arm64 mode | `.vscode/c_cpp_properties.json` |
| Problem matcher | gcc output format | `.vscode/tasks.json` |

The build task is the only build step. Nothing in the repository runs a build for all files.

## Hosting

Hosted on GitHub as a repository. No CI workflow, Dockerfile or hosting configuration exists in the repository (checked by listing the files).

## Environments

| Environment | How it is reached |
|-------------|-------------------|
| Learner's or maintainer's machine | Clone of the repository, VS Code, and a `g++-15` compiler |
| GitHub | Browser view of the Markdown files |

## Environment variables

Not applicable: the code reads no environment variables and no configuration file names any.

| Environment variable | Purpose | Required |
|----------------------|---------|----------|
| None | Not applicable | Not applicable |

Related: [06-runtime-view.md](06-runtime-view.md), [02-architecture-constraints.md](02-architecture-constraints.md).

**Evidence:** `.vscode/tasks.json`, `.vscode/c_cpp_properties.json`, `ARCHITECTURE.md`, `README.md`
