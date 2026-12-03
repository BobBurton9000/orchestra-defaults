# 2026-12-03 — Align the TypeScript Constitution with Tightscript

- Type: Policy maintenance
- Scope: `skills/writing-typescript/SKILL.md`
- Context and evidence: The constitution permitted patterns rejected by Tightscript, including type aliases, union types, `let`, exported factory functions, and explanatory source comments. Its per-module repeated-string guidance and public API restrictions also conflicted with Tightscript's global string extraction policy. The user approved adapting the constitution to Tightscript while leaving the `get` naming guidance unchanged.
- Decision or change: Removed type-alias and union-type permissions, prohibited `let`, aligned comment and repeated-string requirements with Tightscript, and changed module composition guidance from exported factory functions to exported factory classes. Permitted shared scalar constants through public entry points when Tightscript's global rule requires one. Updated DTO/result, external declaration, file-structure, export, and compliance guidance to avoid other Tightscript conflicts. Preserved the existing query naming rule for `get`.
- Observed result: `bash orchestra-manifest.sh --check /home/bob/repo/orchestra-defaults` reported the manifest up to date. `git diff --check` passed. No automated tests specifically cover this Markdown policy change.
