# C4 Level 3: Component, Array Solutions

This diagram zooms into the Array Solutions container. It is for developers. The Problem Index and the Editor Configuration are small containers, so they have no component diagram: the index is one Markdown table, and the configuration is two JSON files.

## Array Solutions

Each solution is a standalone program. The ten files are grouped here by technique (inferred from the code). The groups do not call each other, and no file includes another solution.

```mermaid
flowchart TB
    subgraph arrBoundary ["Array Solutions [Container: C++17 standalone programs]"]
        inplace["<b>In-place rearrangement</b><br/>[Component: C++ functions]<br/>Reverse, rotate and move zeros in the caller's vector"]
        scan["<b>One-pass scans</b><br/>[Component: C++ functions]<br/>Second largest, maximum subarray and profit in one pass"]
        sorting["<b>Sorting and placement</b><br/>[Component: C++ functions]<br/>Sort-based search, cyclic placement and majority voting"]
    end

    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class inplace,scan,sorting c4component
    style arrBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Source path | Responsibility |
|---------|------|-------------|----------------|
| In-place rearrangement | Component (group) | `Greeks For Greeks/Array/` | Changes the caller's vector: `reverseArray`, `rotateArr`, `pushZerosToEnd` |
| One-pass scans | Component (group) | `Greeks For Greeks/Array/` | Reads the data once: `getSecondLargest`, `maxSubarraySum`, `maxProfit` (two files) |
| Sorting and placement | Component (group) | `Greeks For Greeks/Array/` | `getMinDiff` (sorts), `missingNumber` (cyclic placement), `findMajority` (voting) |

## Relationships

No arrows between the groups. Each solution file stands alone, so the diagram has no internal calls. The build task compiles one file at a time (see [Level 2](02-container.md)).

**Evidence:** `Greeks For Greeks/Array/`, `.vscode/tasks.json`, `ARCHITECTURE.md`
