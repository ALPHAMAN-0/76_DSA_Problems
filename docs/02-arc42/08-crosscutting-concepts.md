# 8. Crosscutting concepts

The concepts below apply across the solution files. Each row says how the concept appears in this repository.

| Concept | How it appears in the repository |
|---------|----------------------------------|
| Authentication and authorisation | Not applicable: no users, accounts or access control exist in the code. |
| Input validation | Not applicable as a concept. The functions assume valid, non-empty input. Some do not check size (see [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md), R-02). |
| Error handling | Not applicable as a concept. No exceptions, error codes or logging are used. Invalid input can cause undefined behaviour in C++. |
| Logging | Not applicable: the solutions print results with `cout` in `main` only. |
| Persistence | Not applicable: no database, file store or cache exists. |
| Internationalisation | Not applicable: the text is English. |
| Configuration | Editor settings only, in `.vscode/tasks.json` and `.vscode/c_cpp_properties.json`. No environment variables are read. |
| Testing | No automated tests exist. Sample inputs in the four `main` functions are the only check. |
| Code style | Comments explain each step. Files use `using namespace std;`. Names follow the problem title. |
| Memory | Solutions use `std::vector` and mostly work in place. See the notes on mutation below. |
| Portability | Two files include `bits/stdc++.h`, a GCC/libstdc++ header. The editor is set up for Apple clang++ (inferred risk, see R-09). |
| Security | Not applicable: no network, secrets or user input are handled. |

## Notes on mutation

Several functions take `vector<int>&` and change the caller's data in place. These five change it:

- `reverseArray` (`Greeks For Greeks/Array/Array Revers.cpp`) reverses it. This is the intended result.
- `pushZerosToEnd` (`Greeks For Greeks/Array/Move All Zeros to End of Array.cpp`) moves zeros to the end. This is the intended result.
- `rotateArr` (`Greeks For Greeks/Array/Rotate An array.cpp`) rotates it. This is the intended result.
- `getMinDiff` (`Greeks For Greeks/Array/Minimize the maximum difference between the heights.cpp`) sorts it first. The caller's order changes.
- `missingNumber` (`Greeks For Greeks/Array/smallest missing possitive number.cpp`) reorders it while it places values. The caller's order changes.

The other functions take the vector by reference (or by const reference) and do not change it.

Related: [05-building-block-view.md](05-building-block-view.md), [10-quality-requirements.md](10-quality-requirements.md).

**Evidence:** `Greeks For Greeks/Array/`, `.vscode/tasks.json`, `.vscode/c_cpp_properties.json`
