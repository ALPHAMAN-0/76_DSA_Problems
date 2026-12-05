# 8. Crosscutting concepts

| Concept | How it appears in the repository |
|---------|----------------------------------|
| Authentication and authorisation | Not applicable: no users, accounts or access control exist in the code. |
| Input validation | Not applicable as a concept. The functions assume valid, non-empty input. Some do not check size (see [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md)). |
| Error handling | Not applicable as a concept. No exceptions, error codes or logging are used. Invalid input can cause undefined behaviour in C++. |
| Logging | Not applicable: the solutions print results with `cout` in `main` only. |
| Persistence | Not applicable: no database, file store or cache exists. |
| Internationalisation | Not applicable: the text is English. |
| Configuration | Editor settings only, in `.vscode/tasks.json` and `.vscode/c_cpp_properties.json`. No environment variables are read. |
| Testing | No automated tests exist. Sample inputs in some `main` functions are the only check. |
| Code style | Comments explain each step. Files use `using namespace std;`. Names follow the problem title. |
| Memory | Solutions use `std::vector` and work in place. Some functions change the caller's vector by reference. |
| Security | Not applicable: no network, secrets or user input are handled. |

## Notes on mutation

Several functions take `vector<int>&` and change the caller's data in place. This is the
intended result for the reverse, rotate, zero-move and missing-number problems. The
missing-number function also reorders the input vector (observed in its loop).

Related: [05-building-block-view.md](05-building-block-view.md), [10-quality-requirements.md](10-quality-requirements.md).
