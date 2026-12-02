# Historical evidence, regressions and audit candidates

Evidence: attached repository, README/CHANGELOG, 43 Git commits through 88debd5, and relevant initial portion of the 3325-line historical conversation (Imgur work through v2.1; later blocks concern other repositories). Historical responses are not proof of current behavior. Exclude all other project-specific instructions, including line-ending normalizer and member-summary-generator algorithms, their test frameworks, exit codes, fixtures and encoding decisions. General coding standards remain intact.

## Protected historical fixes

| Evidence | Regression / decision | Required invariant |
|---|---|---|
| v1.4 | Release-mode upload hang | Test actual asynchronous completion in Release; no blocking UI wait. |
| v1.4.1 | Markdown Copy copied BBCode | One formatter, correct selected format. |
| ec9eeb2 (v2.0) | Eight textboxes made UI bulky | Compact selectors, one result and Copy/Open; no silent redesign. |
| v2.0 | Selecting file started upload | Preview then explicit confirmation. |
| v2.0 | Obsolete 2 MiB limit and PNG quality loop froze UI | Current byte limits; opt-in JPEG compression off UI thread; preserve animation. |
| v2.0 | Abort error dialog and freeze | Cancellation distinct from failure; no wait on UI thread. |
| v2.0 | Error/cancel left UI disabled, drag/drop unavailable | Restore idle state on every terminal path. |
| v2.0 | Temp compression files accumulated | Cleanup only owned temps, no source modification. |
| v2.0 | Preview black borders, no size/file info | Zoom/resizable preview; independent bitmap; visible file details. |
| v2.0 | Non-HTTPS result links | HTTPS direct/share/thumbnail links; verify embed semantics separately. |
| v2.0 | Explorer byte-size rounding | StrFormatByteSizeEx truncate flag 2. |
| v2.0 | Unhelpful missing INI error | Full path, instructions and placeholders for first run. |
| de1e37a, v2.1 | Client-ID only caused all uploads anonymous | Explicit Account vs Anonymous, no silent fallback. |
| v2.1 | Program Files unsuitable for account writes | Per-user DPAPI Account.dat, keep mode after sign-out. |
| v2.1 | Revoked token caused repeated failures | Clear rejected authorization; preserve on transient errors. |
| v2.1 | Split arrow too small; color mixing overflow | Width 40 for Upload, correct hit test, widen channel arithmetic. |
| 6fe176e, 9bc8a7a | NuGet migration and resource FileLoadException | Current PackageReference/false resource flag; do not reintroduce SRE. |
| 9082595 | Decorative dashed lines in XML comments | Preserve clean Microsoft-style docs. |
| 88debd5 | Latest Main changes | Use random temp name and exception-safe cleanup from current file; inspect actual diff before replacing. |

## Current static audit candidates (not reproduced)

These are risks to investigate when relevant, not mandatory unsolicited changes. Never preserve a defect as a contract. Reopen exact code and add focused tests before claiming a fix.

- HIGH: `StartUpload` passes cancellation token to Task.Factory.StartNew after disabling controls. Cancellation before delegate begins can prevent cleanup; outer callback may cancel an old/no API CTS before `UploadImageAsync` creates its new CTS. Snapshot per-operation CTS/token, avoid state coupling and restore UI exactly once. `UploadImage` invokes UI before Try; error event restores idle early, normal success also restores before final cleanup/status. A new upload could overlap old callbacks or CTS disposal.
- HIGH: `UploadImageAsync` is synchronous polling around WebClient, shared responseAsync/asyncError/cts fields, DEBUG tight spin vs RELEASE Sleep/DoEvents, no explicit deadline. Completion error path with ObjectDisposedException inner exception can reach e.Result. Cancel can return before completion; per-request state, bounded wait, terminal outcome and disposal need verification. Base64 File.ReadAllBytes + encoded form may multiply memory; test bounded streaming if transport changes, preserve API contract.
- HIGH: `ImageTools.CompressImage` has no cancellation or iteration bound; replaces bmp on resize without disposing old instance; cleanup outside Finally, cumulative resizePercent, possible invalid dimensions. Current UI can abort upload after compression, not stop compression itself. Never imply conversion is lossless or always reaches target. JPEG output filename random means metadata title/description may change from original.
- HIGH: `Main` has no explicit worker shutdown policy; synchronous Invoke can target disposed handle. `OnAsyncError` shows MessageBox from callback thread with no UI owner, reenables controls before worker ends. Test close/abort during refresh/upload/cleanup and prevent late state updates.
- HIGH: `UserAccountStore.ReadValues` treats read failures like missing file, then writes non-atomically using File.WriteAllLines; process-local lock is not cross-process protection. SaveUploadMode/ClearAccount results ignored in Main; sign-out may report success when persisted token remains. Preserve current keys/DPAPI entropy, handle failure and recovery explicitly. Review raw HTTP error messages for secret leakage; never use user's real credentials in tests.
- MEDIUM: synchronous preview loading and separate resolution decode on UI thread; potential unbounded decode memory, partially allocated preview bitmap on draw failure. SetPreview may dispose same instance if assigned again (non-logo); verify ownership. Main startup INI reads and End may interfere with design-time/test hosting.
- MEDIUM: `ImgurUrlFormatter.Format` has unreachable Markdown alternative; current tests and UsesSize establish post-level Markdown. `GetThumbnail` uses AbsoluteUri with Path methods; verify query/fragment and response URI validation. Don't invent thumbnail availability guarantees or open arbitrary returned URLs.
- MEDIUM: outdated SRE redirect and residual package HintPaths after migration; test clean restore/resolution before removing them. No claim they cause a real build failure today.
- MEDIUM: `IniFileManagerTests` does not restore shared FilePath; add cleanup isolation before changing parallelism. UI painting tests are not designer validation or interactive Windows reproduction.

## Rejected or superseded approaches

No synchronous wait for worker on UI, no PNG quality-loop compression, no destruction of animation, no automatic anonymous fallback, no old 2 MiB limit, no return to multi-textbox UI, no working-directory token storage or embedded credentials, no restored SRE workaround solely from historical transcript. The official Markdown link differs from Markdown (Image); keep current tested selection semantics, not an optional historical suggestion. The reported designer incident was resolved without confirmed cause. Do not assert that a particular cache deletion or test project caused it.
