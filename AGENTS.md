# Rdux repository instructions

These instructions apply to work in this repository and define the baseline policy that every Rdux fork must carry in its own root `AGENTS.md`.

## Rdux terminology policy

- Preserve Rdux's intentional terminology choices when editing, refactoring, importing, or synchronizing code.
- Do not reintroduce terminology that Rdux has deliberately replaced, including `master`/`slave` in applicable project vocabulary and `blacklist`/`whitelist` where `denylist`/`allowlist` or a more precise description is appropriate.
- Prefer names that describe actual technical behavior and protocol roles. Do not perform blind global replacements: inspect context, preserve wire-level, hardware, ABI, on-disk, and interoperability semantics, and document compatibility handling where needed.
- Avoid adversarial or personifying labels such as `killer`/`victim` for processes, threads, tasks, or execution contexts. Prefer role- and operation-based names such as `requesting_context` and `target_context`, or `termination_requester` and `termination_target`, when those names accurately describe the relationship. For state, describe the actual condition (for example, `termination_requested`, `being_terminated`, or `terminated`) rather than implying intent or agency.
- Choose terminology according to the specific operation. A process that requests termination is not necessarily the process that performs final cleanup; a target may cooperate with deferred termination, and a scheduler may independently confirm that it is no longer runnable. Names must not collapse these distinct roles or stages.
- Treat terminology policy as an intentional Rdux divergence from upstream, not as accidental drift to be overwritten.

## Upstream synchronization and conflict resolution

Whenever pulling, merging, rebasing, cherry-picking, or otherwise importing changes from upstream:

1. Identify the upstream commits and files being imported.
2. During conflict resolution, preserve Rdux-specific terminology and naming decisions unless a deliberate, reviewed policy change says otherwise.
3. Inspect cleanly auto-merged files too. A conflict-free merge can still silently reintroduce upstream terminology.
4. Search changed files and the resulting tree for prohibited legacy forms, case variants, plural forms, compound identifiers, comments, documentation, tests, scripts, configuration, generated files, and metadata.
5. Review each match in context. Do not rename protocol-defined fields, external symbols, hardware registers, or compatibility surfaces in ways that break interoperability.
6. Record intentional exceptions, compatibility aliases, and migration rationale in the relevant change or audit record.
7. Run relevant tests and report the upstream revision, conflict decisions, terminology checks, and verification results.

## Required repository documentation

Every Rdux fork must:

- Maintain a root-level `AGENTS.md` containing the repository's applicable Rdux instructions and any project-specific additions.
- Link to that `AGENTS.md` near the top of its root `README.md`, so contributors encounter the policy before contributing.
- Keep the instructions synchronized with the Rdux terminology policy and update them when that policy changes.

These instructions do not authorize unsafe or semantically incorrect renames. Technical correctness, compatibility, and explicit review remain mandatory.
