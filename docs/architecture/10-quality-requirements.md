# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
    q["Quality of the DSA collection"] --> learn["Learnability"]
    q --> disc["Discoverability"]
    q --> corr["Correctness"]
    q --> cons["Consistency"]
    learn --> c1["Comments explain each step"]
    disc --> d1["One table lists every problem"]
    corr --> r1["Edge cases handled"]
    cons --> n1["Same file naming pattern"]
```

## Quality scenarios

No numeric targets exist in the repository. The scenarios below describe what a reader
or reviewer would check by reading. None is verified by an automated test.

| ID | Quality | Scenario | Check today |
|----|---------|----------|-------------|
| QS-01 | Learnability | A learner opens `Greeks For Greeks/Array/Kadane's Algorithm.cpp` and can follow each step from its comments. | Manual reading. Comments are present in all ten Array files. |
| QS-02 | Discoverability | A learner finds a problem by category in `README.md` and reaches its video and LeetCode link. | Manual reading. Links are not checked by any tool. |
| QS-03 | Correctness | A reader runs the solution for a valid input and gets the expected result. | Manual only. No test file exists. |
| QS-04 | Correctness | A reader passes an empty vector to `Greeks For Greeks/Array/Rotate An array.cpp` or `Greeks For Greeks/Array/Kadane's Algorithm.cpp`. The code must not crash or read out of range. | Fails by reading: the code has no empty-input guard (see risks R-02). |
| QS-05 | Consistency | A contributor adds a new Array file named after its problem in Title Case. | Manual reading. Naming follows the Array folder. |
| QS-06 | Portability | A reader with another compiler builds one file with the C++17 standard. | Unverified. Build task names a specific compiler. |

Related: [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md), [../requirements/traceability-matrix.md](../requirements/traceability-matrix.md).
