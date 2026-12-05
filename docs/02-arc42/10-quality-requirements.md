# 10. Quality requirements

The quality goals are in [§1](01-introduction-and-goals.md). This section lists the scenarios that test them.

## Quality tree

```mermaid
flowchart LR
    q["Quality of the DSA collection"] --> learn["Learnability"]
    q --> disc["Discoverability"]
    q --> corr["Correctness"]
    q --> cons["Consistency"]
    learn --> qs1["QS-01"]
    disc --> qs2["QS-02"]
    corr --> qs3["QS-03, QS-04"]
    cons --> qs5["QS-05"]
    corr --> qs6["QS-06"]
```

## Quality scenarios

No numeric targets exist in the repository. The scenarios below describe what a reader or reviewer would check by reading. None is verified by an automated test.

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Learnability | A learner opens `Greeks For Greeks/Array/Kadane's Algorithm.cpp` and can follow each step from its comments. | Manual reading. Comments are present in all ten Array files. | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-02 | Discoverability | A learner finds a problem by category in `README.md` and reaches its video and LeetCode link. | Manual reading. All 76 rows have both links. Links are not checked by any tool. | FR-01, FR-02 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-03 | Correctness | A reader runs a solution for a valid input and gets the expected result. | Manual only. Target not defined. No test file exists. | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-04 | Correctness | A reader passes an empty vector to `Greeks For Greeks/Array/Rotate An array.cpp`, `Greeks For Greeks/Array/Kadane's Algorithm.cpp` or `Greeks For Greeks/Array/Stock by and Sell max on transaction.cpp`. The code must not crash or read out of range. | Fails by reading: the code has no empty-input guard (see R-02). | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-05 | Consistency | A maintainer adds a new Array file named after its problem in Title Case. | Manual reading. Naming follows the Array folder. | None |
| QS-06 | Portability | A reader with another compiler (for example Apple clang++ with libc++) builds one file with the C++17 standard. | Unverified. The build task names `g++-15`. Two files include `bits/stdc++.h` (see R-09). | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

Related: [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md), [RTM](../05-rtm/README.md).

**Evidence:** `README.md`, `Greeks For Greeks/Array/`, `.vscode/tasks.json`, `.vscode/c_cpp_properties.json`
