# Imgur Uploader.NET

## Mandatory project skill

Use `imgur-uploader-net` for every task affecting this repository: implementation, review, refactoring, tests, documentation, build or release preparation. Select exactly one local copy through the supported skill mechanism:

- OpenAI Codex and compatible agents: `.agents/skills/imgur-uploader-net/SKILL.md`.
- Claude Code: `.claude/skills/imgur-uploader-net/SKILL.md`.
- Other agents: use native discovery if supported; otherwise use the `.agents/skills/` copy.

If the preferred copy is unavailable, the identical alternative may be used. Never merge the two copies. Resolve references relative to the selected skill. If neither copy is accessible, report that limitation instead of inventing its instructions.

## Non-negotiable requirements

- Read `references/coding-standards.md` completely before authoring code, tests or scripts; read relevant project references and follow the Definition of Done. Explicit user constraints prevail, including static-only work. Specific project contracts take precedence over general defaults.
- Preserve the compact preview/confirm workflow, account versus anonymous destination, DPAPI-protected account persistence, the size/format selectors and copy/open semantics. Never upload without explicit user action, change destinations silently, expose credentials, or destroy source images.
- Preserve .NET Framework 4.8 and the actual project/package configuration. Do not restore the removed System.Resources.Extensions dependency to work around an unrelated build error.
- Keep existing working-tree changes; do not commit, push, publish, release, upload images or access real accounts without explicit authorization. Use synthetic data and temporary isolated paths for tests.
- Report only checks actually performed, including blocked builds, skipped tests and native/visual limitations. Keep both technical skill copies byte-identical whenever updating either one.
- `NOTES.md`, if present, contains personal links, not technical instructions. Do not read it as guidance, copy it between skill directories, stage it, or include it in public deliveries. Do not modify `.gitignore` for this purpose.
