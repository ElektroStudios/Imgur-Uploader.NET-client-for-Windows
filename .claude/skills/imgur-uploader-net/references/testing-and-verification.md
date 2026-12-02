# Testing and verification

## Existing tests

- MSTest 4.5.2 net48 references real WinExe. Nine classes: AccountUiTests, CustomControlsTests, FileInfoTests, ImageToolsTests, ImgurAccountTests, ImgurImageAndApiTests, ImgurUrlFormatterTests, IniFileManagerTests, UserAccountStoreTests. 175 TestMethod attributes at inspected revision (not a runner count). No xUnit migration. Use existing assertions and naming style. Preserve test registration and actual framework target.
- AccountUiTests use reflection for zone and OnPaint, render onto bitmaps and check actual color states; dialog tests construct with synthetic client ID, don't authorize. Native control tests require Windows/STA when appropriate, not a stub. Prefer a deterministic STA host for new UI tests, bounded waits and cleanup. Avoid Main constructor's real INI/profile side effects and End. Avoid recursive control-tree traversal in new tests; existing recursion is not a precedent for new code.
- UserAccountStoreTests redirect FilePath into GUID temp folder and restore original in TestCleanup; IniFileManagerTests currently redirect shared FilePath but do not restore it (candidate). Restore FilePath, TextEncoding, shared parser state and culture in Finally/cleanup. Do not enable assembly parallelism while mutable globals are shared; explicitly isolate global-state tests. DPAPI, GDI+ and shlwapi byte formatting require native Windows for authoritative verification.
- Keep existing formatter and OAuth parser tests; add deterministic transport seam for HTTP status/cancellation and fake token rotation, invalid/expired/revoked tokens, no anonymous fallback, save/clear failure, cancellation before CTS allocation and while refresh/compress, no stale completion, source byte integrity, temp cleanup. Use only synthetic tokens and local fixture files; no actual Imgur credentials, account changes, uploads or browser opens in automated tests.
- Historical conversation reports 34 ImgurAccountTests, 20 UserAccountStoreTests, 18 AccountUiTests passing under Mono; 17 legacy failures (5 shlwapi, 12 VB LikeOperator) were attributed to environment. These are historical claims, not verified here. Don't dismiss current Windows failures on that basis. Never change tests solely to make red green, add broad suppression or skip a genuine regression.

## Windows verification procedure

Use actual Visual Studio MSBuild and .NET Framework 4.8 Developer Pack, NuGet and dotnet test SDK. Locate installed tools through PATH or vswhere; do not assume Linux/Mono is equivalent or install dependencies without permission. Run from repository root in PowerShell 5.1. If requested static-only, skip all commands and describe static checks. Verify solution/project paths against current worktree.

```powershell
$solution = Join-Path (Get-Location).Path 'Source\Imgur Uploader.NET.sln'
$testProject = Join-Path (Get-Location).Path 'Source\Imgur Uploader.NET.Tests\Imgur Uploader.Net.Tests.vbproj'
$results = Join-Path ([IO.Path]::GetTempPath()) ('ImgurUploader-tests-' + [Guid]::NewGuid().ToString('N'))
[IO.Directory]::CreateDirectory($results) | Out-Null
& nuget restore $solution
if ($LASTEXITCODE -ne 0) { throw 'NuGet restore failed.' }
& msbuild $solution /p:Configuration=Release /p:GenerateResourceUsePreserializedResources=false /maxcpucount
if ($LASTEXITCODE -ne 0) { throw 'Build failed.' }
& dotnet test $testProject -c Release --no-build --results-directory $results --logger 'trx;LogFileName=results.trx'
$testExitCode = $LASTEXITCODE
$trx = Join-Path $results 'results.trx'
if (-not (Test-Path -LiteralPath $trx -PathType Leaf)) { throw 'No TRX produced.' }
[xml]$xml = Get-Content -LiteralPath $trx -Raw
$counters = $xml.SelectSingleNode("//*[local-name()='ResultSummary']/*[local-name()='Counters']")
if ($null -eq $counters) { throw 'No result counters.' }
$total = [int]$counters.GetAttribute('total')
$executed = [int]$counters.GetAttribute('executed')
$passed = [int]$counters.GetAttribute('passed')
Write-Host "Tests: $passed passed / $total total; executed: $executed; exit: $testExitCode"
if ($testExitCode -ne 0 -or $total -le 0 -or $executed -ne $total -or $passed -ne $total) { throw 'Suite not fully passed; inspect TRX.' }
```

This is an example procedure, not a claimed execution. Report all warnings, actual test counts and reasons for skips, failures, not executed or inconclusive outcomes; don't call a subset the full suite. Never use --no-build with stale outputs. A clean checkout restore is especially important given residual HintPaths and resource redirect. If unable to build Windows target, distinguish static review, portable logic probes and native checks. Do not patch production files solely to run under a different runtime. Verify AppVeyor artifact listing excludes tests and private configuration before publishing; do not publish yourself. Manual OAuth/real upload validation requires explicit permission and user-controlled nonsensitive test image; otherwise report unverified.
