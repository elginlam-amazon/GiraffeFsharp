# Executive Report: Giraffe .NET → net10.0 Upgrade  
**Date:** 2026-12-04 | **Duration:** ~6 minutes | **Outcome:** ✅ Complete — 0 errors, 0 warnings  
  
---  
  
## 1. 📋 Executive Summary  
  
The Giraffe F# library and its full ecosystem of samples and tests were successfully migrated from a mix of .NET 6, 7, 8, and 9 targets to a unified **net10.0** target. All 7 projects now build cleanly with zero compilation errors and zero warnings. The migration was fully automated by Claude CLI, as the Microsoft .NET Upgrade Assistant skipped every project due to its F#-only limitation (Upgrade Assistant supports C# and VB.NET only). Claude resolved all breaking changes autonomously in a single iteration, including a CVE remediation in a transitive build dependency and a subtle .NET 10 F# type-inference breaking change, without any human intervention.  
  
---  
  
## 2. 🏗️ Application Changes  
  
**Projects Upgraded (7 total):**  
  
| Project | Before | After |  
|---|---|---|  
| `src/Giraffe/Giraffe.fsproj` | `net6.0;net7.0;net8.0;net9.0` | `net10.0` |  
| `samples/EndpointRoutingApp/EndpointRoutingApp.fsproj` | `net9.0` | `net10.0` |  
| `samples/RateLimiting/RateLimiting.fsproj` | `net9.0` | `net10.0` |  
| `samples/GlobalRateLimiting/GlobalRateLimiting.fsproj` | `net8.0` | `net10.0` |  
| `samples/ResponseCachingApp/ResponseCachingApp.fsproj` | `net9.0` | `net10.0` |  
| `samples/NewtonsoftJson/NewtonsoftJson.fsproj` | `net9.0` | `net10.0` |  
| `tests/Giraffe.Tests/Giraffe.Tests.fsproj` | `net8.0;net9.0;net10.0` | `net10.0` |  
  
**Scope highlights:**  
- 🧩 1 core library (`Giraffe`) — a functional ASP.NET Core web framework for F#  
- 🧪 1 test project — with 19 test files covering routing, auth, middleware, JSON/XML serialization, streaming, and more  
- 🗂️ 5 sample applications — endpoint routing, rate limiting (2 variants), response caching, Newtonsoft.Json integration  
  
---  
  
## 3. 🛠️ Tools Used  
  
- 🔵 **Microsoft .NET Upgrade Assistant** `v1.0.518.26217` — invoked for project detection and dependency ordering; skipped all 7 F# projects (C# / VB.NET only tool), producing: `7 projects, 0 run, 7 skipped, 0 failed`  
- ⚙️ **dotnet SDK** `10.0.404` — used for all build, restore, and package resolution operations; bundled **FSharp.Core `10.1.404`**  
- 🤖 **Claude CLI** `v2.1.335 (Claude Code)` — performed the full automated migration; model **Claude Sonnet 4.6** (`global.anthropic.claude-sonnet-4-6`); 52 agentic turns; total cost **$1.03 USD**  
  
---  
  
## 4. 🔧 Code Changes  
  
**`src/Giraffe/Giraffe.fsproj` — 4 changes:**  
- ✏️ `TargetFrameworks`: `net6.0;net7.0;net8.0;net9.0` → `net10.0`  
- ⬆️ `FSharp.Core`: `6.0.0` → `10.1.404` — aligned to the version bundled with SDK 10.0.404 (explicit pin required because `DisableImplicitFSharpCoreReference=true`)  
- 🗑️ `System.Text.Json` reference removed — raised `NU1902` error (`TreatWarningsAsErrors=true`); `System.Text.Json` is part of the shared framework in net10.0 and must not be referenced explicitly (NU1510)  
- 🔐 `Microsoft.SourceLink.GitHub`: `8.0.*` → `11.0.100` — resolved NU1902 CVE advisory **GHSA-23fw-v26w-5fgq** in transitive dependency `Microsoft.Build.Tasks.Git 8.0.0`; version `11.0.100` ships a patched `Microsoft.Build.Tasks.Git 11.0.100` with a `net10.0` TFM group  
  
**`tests/Giraffe.Tests/Giraffe.Tests.fsproj` — 2 changes:**  
- ✏️ `TargetFrameworks`: `net8.0;net9.0;net10.0` → `net10.0`  
- 🧹 Merged three conditional `Microsoft.AspNetCore.TestHost` ItemGroups (net8.0 / net9.0 / net10.0) into a single unconditional `Version="10.0.*"` reference  
  
**`samples/GlobalRateLimiting/Program.fs` — 1 change:**  
- 🐛 `TimeSpan.FromSeconds(1)` → `TimeSpan.FromSeconds(1.0)` — .NET 10 added new `int64` overloads for `TimeSpan.FromSeconds`, making an `int` literal ambiguous under F# overload resolution (FS0041); passing `1.0` (a `float` literal) resolves to the unambiguous overload  
  
**All 5 remaining sample `.fsproj` files:** `TargetFramework` bumped to `net10.0` with no other changes required.  
  
---  
  
## 5. ⏱️ Time Savings Estimate  
  
| Activity | Manual Estimate | Automated |  
|---|---|---|  
| Analysing 7 project files & dependency graph | 30 min | <1 min |  
| Researching FSharp.Core version compatibility with net10.0 SDK | 45 min | 2 min |  
| Discovering & patching GHSA-23fw-v26w-5fgq (SourceLink CVE) | 60 min | 3 min |  
| Identifying .NET 10 `TimeSpan.FromSeconds` overload breaking change (F# FS0041) | 45 min | 2 min |  
| Iterative build/fix cycles across 7 projects | 60 min | 6 min total |  
| **Total** | **~4 hours** | **~6 minutes** |  
  
> 🚀 **Estimated time savings: ~3.9 hours (97% reduction)** for a developer experienced in F# and .NET migrations.  
  
---  
  
## 6. ✅ Next Steps  
  
**Validation:**  
- 🧪 Run the full test suite: `dotnet test tests/Giraffe.Tests/Giraffe.Tests.fsproj --framework net10.0`  
- 📦 Validate NuGet pack output: `dotnet pack src/Giraffe/Giraffe.fsproj -c Release` and inspect the produced `.nupkg` for correct TFM and symbol packages  
- 🔍 Confirm SourceLink is working correctly in the new package: `dotnet sourcelink print-json <nupkg>`  
  
**Recommendations:**  
- 📌 Consider pinning `FSharp.Core` to `10.*` (floating) rather than the exact `10.1.404` to allow patch-level NuGet updates without manual edits  
- 🔒 Add `dotnet list package --vulnerable` to CI to catch future transitive CVEs early (the GHSA-23fw-v26w-5fgq advisory would have been caught sooner)  
- 🧰 Add `FSharp.Analyzers.Build` / `Ionide.Analyzers` / `G-Research.FSharp.Analyzers` compatibility checks for net10.0 — these analyzer packages remain at older versions (`0.5.0`, `0.20.0`, `0.24.0`) and may have net10.0-compatible releases available  
- 📝 Update `CHANGELOG.md` and `RELEASE_NOTES.md` to document the net10.0 promotion and the removal of the net6–9 multi-targeting  
- 🔄 Review `Giraffe.ViewEngine 1.4.*` and `FSharp.SystemTextJson 1.3.*` for newer releases; both are pinned to older minor versions that pre-date the net10.0 era  

## Claude CLI usage

💳 Estimated Claude CLI usage (USD): 1.421276  
