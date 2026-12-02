---
name: imgur-uploader-net
description: >-
  Maintain Imgur Uploader.NET, the VB.NET WinForms net48 desktop image uploader. Use for code review, UI, OAuth PIN authorization, DPAPI account persistence, anonymous/account uploads, image preview and compression, cancellation, URL formatting, MSTest, CI and releases. Usar al revisar, corregir, refactorizar o ampliar Imgur Uploader.NET; preservar sus contratos y regresiones.
---

# Imgur Uploader.NET maintenance protocol

## Mandatory workflow

1. Read [coding standards](references/coding-standards.md) in full before writing code, tests or scripts and [repository and standards](references/repository-and-standards.md) before touching the project. Verify the actual checkout; historic evidence is not a replacement for current source.
2. Trace the affected call chain, public API, event wiring, native/resource ownership, cancellation and data boundaries. Read the relevant references below. Preserve existing behavior unless a change is requested or a demonstrated defect needs correction.
3. For account/authentication changes read [authorization and account storage](references/authorization-and-account-storage.md); for network, upload or cancellation read [upload lifecycle](references/upload-and-cancellation.md); for image work read [imaging and compression](references/imaging-and-compression.md); for result generation read [URL formats](references/url-formats.md); for visual work read [UI and controls](references/ui-and-controls.md).
4. Review [historical lessons and audit candidates](references/lessons-and-regressions.md) before refactoring. Do not revive rejected approaches or turn open defects into required behavior. Use only evidence applicable to this repository.
5. Follow [testing and verification](references/testing-and-verification.md) and [delivery and release](references/delivery-and-release.md). Honor static-only requests; never use real secrets or real uploads as default tests.

## Definition of Done

- Account uploads remain account uploads; anonymous uploads are chosen explicitly. No implicit anonymous fallback, unexpected sign-in, publish/share action or upload during preview. No secret leakage or mutation of original image files.
- UI is responsive and consistent after success, cancellation, error and close; verify operation identity, worker termination and resource ownership rather than relying on a successful compile.
- Existing public contracts, project registration, format/size selector order, DPAPI schema, native interop, source encodings and repository conventions remain valid.
- Tests cover affected boundaries, including negative paths; no weakened assertions or unexplained skips. Report actual build/test results and native/manual checks still needed.
- Preserve the user's local modifications and release scope. Do not commit or publish. Deliver the requested files and English commit text when code changes warrant it; explain results in Spanish.
