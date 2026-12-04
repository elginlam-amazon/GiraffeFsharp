# Migration Summary: .NET 6–9 → net10.0

## Changes Made

### Project file updates (TargetFramework → net10.0)

| Project | Before | After |
|---|---|---|
| `src/Giraffe/Giraffe.fsproj` | `net6.0;net7.0;net8.0;net9.0` | `net10.0` |
| `samples/EndpointRoutingApp/EndpointRoutingApp.fsproj` | `net9.0` | `net10.0` |
| `samples/RateLimiting/RateLimiting.fsproj` | `net9.0` | `net10.0` |
| `samples/GlobalRateLimiting/GlobalRateLimiting.fsproj` | `net8.0` | `net10.0` |
| `samples/ResponseCachingApp/ResponseCachingApp.fsproj` | `net9.0` | `net10.0` |
| `samples/NewtonsoftJson/NewtonsoftJson.fsproj` | `net9.0` | `net10.0` |
| `tests/Giraffe.Tests/Giraffe.Tests.fsproj` | `net8.0;net9.0;net10.0` | `net10.0` |

### Package updates (`src/Giraffe/Giraffe.fsproj`)

- **FSharp.Core**: `6.0.0` → `10.1.404` (matches SDK 10.0.404 implicit version)
- **System.Text.Json**: removed explicit reference (NU1510 — auto-available from the shared framework in net10.0)
- **Microsoft.SourceLink.GitHub**: `8.0.*` → `11.0.100` (fixes NU1902 CVE in transitive `Microsoft.Build.Tasks.Git 8.0.0` / GHSA-23fw-v26w-5fgq)

### Test project cleanup (`tests/Giraffe.Tests/Giraffe.Tests.fsproj`)

- Merged three conditional `Microsoft.AspNetCore.TestHost` ItemGroups (net8.0, net9.0, net10.0) into a single unconditional reference at `10.0.*`.

### Code fix (`samples/GlobalRateLimiting/Program.fs`)

- `TimeSpan.FromSeconds(1)` → `TimeSpan.FromSeconds(1.0)`: .NET 10 added new `int64` overloads for `TimeSpan.FromSeconds`, making an `int` literal ambiguous (FS0041). Passing `1.0` resolves to the unambiguous `float` overload.

## Build result

All 7 projects build with **0 errors, 0 warnings**.

## Next steps

None — migration is complete.
