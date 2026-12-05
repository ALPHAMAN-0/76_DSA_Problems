# 5. Building block view

## Level 1: whole repository

The repository has three working parts: the problem index, the Array solutions and the editor settings. The root notes describe them. The whole system is shown as one container diagram in [C4 Level 2](../03-c4-model/02-container.md).

```mermaid
flowchart TD
    index["Problem index<br/>README.md"] -. "lists problems for" .-> cats["Category folders<br/>Greeks For Greeks"]
    cats --> arr["Array solutions<br/>Greeks For Greeks/Array"]
    editor["Editor settings<br/>.vscode"] -- "compiles one file with" --> arr
    notes["Root notes<br/>ARCHITECTURE.md, CLAUDE.md, Array.md, ProblemIndex.md"] -. "describe" .-> index
    notes -. "describe" .-> arr
```

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Problem index | Lists 76 problems by category, with a video link, a LeetCode link and an approach note | `README.md` |
| Category folders | Hold solutions, one folder per category. Only `Array` is populated. | `Greeks For Greeks/` |
| Array solutions | Ten C++ files, one per array problem | `Greeks For Greeks/Array/` |
| Editor settings | Build task for one file (C++17) and IntelliSense settings | `.vscode/` |
| Root notes | Short notes that describe the repository. They are not problem data. | `ARCHITECTURE.md`, `CLAUDE.md`, `Array.md`, `ProblemIndex.md` |
| Setup prompt | A prompt that the root notes were generated from. Not project data. | `Instruction.md` |
| Ignore rules | Files kept out of Git | `.gitignore` |

Note: `ProblemIndex.md` is a component note, not the problem index. The problem index is `README.md`.

## Level 2: Array solutions

The Array solutions are described in [C4 Level 3](../03-c4-model/03-component.md). Each file is standalone: the files do not call each other. The table gives the function, the technique (inferred from the code and comments) and whether the file has a `main`.

| Solution file | Function | Technique (inferred) | Has main |
|---------------|----------|----------------------|----------|
| `Greeks For Greeks/Array/Array Revers.cpp` | `reverseArray` | Two-index swap to reverse in place | No |
| `Greeks For Greeks/Array/Boyer-MooreVoting Algorithm.cpp` | `findMajority` | Boyer-Moore voting for elements above n/3 | Yes |
| `Greeks For Greeks/Array/Kadane's Algorithm.cpp` | `maxSubarraySum` | Kadane's algorithm for the maximum subarray sum | Yes |
| `Greeks For Greeks/Array/Minimize the maximum difference between the heights.cpp` | `getMinDiff` | Sort, then try each split point | Yes |
| `Greeks For Greeks/Array/Move All Zeros to End of Array.cpp` | `pushZerosToEnd` | Two-index partition that keeps the order of non-zero values | No |
| `Greeks For Greeks/Array/Rotate An array.cpp` | `rotateArr` | Left rotation by three reversals | No |
| `Greeks For Greeks/Array/Second Largest.cpp` | `getSecondLargest` | Single pass with two trackers | No |
| `Greeks For Greeks/Array/smallest missing possitive number.cpp` | `missingNumber` | Cyclic placement, then the first gap | Yes |
| `Greeks For Greeks/Array/Stock Buy and Sell.cpp` | `maxProfit` | Sum of every rise between days (many transactions) | No |
| `Greeks For Greeks/Array/Stock by and Sell max on transaction.cpp` | `maxProfit` | Running minimum, best single sale | No |

Two files define a function with the same name, `maxProfit`. They are separate programs, so this causes no conflict.

## Level 2 interfaces

Each solution exposes one function that takes a `vector<int>` (by reference in most files). Mutating functions are listed in [08-crosscutting-concepts.md](08-crosscutting-concepts.md).

Related: [06-runtime-view.md](06-runtime-view.md), [08-crosscutting-concepts.md](08-crosscutting-concepts.md).

**Evidence:** `README.md`, `Greeks For Greeks/Array/`, `.vscode/tasks.json`, `ARCHITECTURE.md`, `Instruction.md`
