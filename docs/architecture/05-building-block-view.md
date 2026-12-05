# 5. Building block view

## Level 1: whole repository

```mermaid
flowchart TD
    index["README md problem index"] --> cats["Greeks For Greeks category folders"]
    cats --> arr["Greeks For Greeks Array solutions"]
    editor[".vscode editor settings"] -. "compiles" .-> arr
    notes["Root notes ARCHITECTURE md CLAUDE md Array md ProblemIndex md"] -. "describes" .-> index
    notes -. "describes" .-> arr
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Problem index | Lists 76 problems by category, with video, LeetCode link and approach note | `README.md` |
| Category folders | Holds solutions, one folder per category. Only Array is populated. | `Greeks For Greeks/` |
| Array solutions | Ten C++ files, one per array problem | `Greeks For Greeks/Array/` |
| Editor settings | Build task for one file (C++17) and IntelliSense settings | `.vscode/` |
| Root notes | Short notes from an earlier documentation pass. They are not problem data. | `ARCHITECTURE.md`, `CLAUDE.md`, `Array.md`, `ProblemIndex.md` |
| Ignore rules | Files kept out of Git | `.gitignore` |

Note: `ProblemIndex.md` is a component note, not the problem index. The problem index is `README.md`.

## Level 2: Array solutions

All ten files are in `Greeks For Greeks/Array/`. The pattern column is inferred from the code comments.

| Solution file | Pattern (inferred) | Has main |
|---------------|--------------------|----------|
| `Greeks For Greeks/Array/Array Revers.cpp` | Two-pointer swap to reverse in place | No |
| `Greeks For Greeks/Array/Boyer-MooreVoting Algorithm.cpp` | Boyer-Moore voting for majority elements above n/3 | Yes |
| `Greeks For Greeks/Array/Kadane's Algorithm.cpp` | Kadane's algorithm for maximum subarray sum | Yes |
| `Greeks For Greeks/Array/Minimize the maximum difference between the heights.cpp` | Sort, then try each split point | Yes |
| `Greeks For Greeks/Array/Move All Zeros to End of Array.cpp` | Two-pointer partition, keeps non-zero order | No |
| `Greeks For Greeks/Array/Rotate An array.cpp` | Rotate left by three reversals | No |
| `Greeks For Greeks/Array/Second Largest.cpp` | Single pass with two trackers | No |
| `Greeks For Greeks/Array/smallest missing possitive number.cpp` | Cyclic placement, then first gap | Yes |
| `Greeks For Greeks/Array/Stock Buy and Sell.cpp` | Sum of every rise between days (many transactions) | No |
| `Greeks For Greeks/Array/Stock by and Sell max on transaction.cpp` | Running minimum, best single sale | No |

The solution files do not call each other. Each file stands alone.

Related: [06-runtime-view.md](06-runtime-view.md), [08-crosscutting-concepts.md](08-crosscutting-concepts.md).
