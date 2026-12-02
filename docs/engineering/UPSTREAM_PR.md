# Upstream PR Draft

## Title

```text
DCP Fork: Fixed issues, Polished and improved.
```

## Body

```md
## Summary

This PR packages verified DCP fixes and quality improvements from the LinsaFTW fork, with focus on P0 metadata-leak safety, V1 compatibility, and validation hardening.

### P0 root cause and fix

- **Root cause:** DCP reminder/reference metadata could leak into model-visible or persisted conversation content in specific paths, creating metadata spam/protocol-corruption risk while compression features remained enabled.
- **Fix:** Keep DCP reference/reminder handling internal to DCP processing, avoid persisting/injecting leaked metadata into canonical/provider-visible content, and preserve compression/pruning behavior.
- **Verification:** Covered by fork regression/unit/lab validation reported in fork evidence; see fork ledger for exact commands, SHAs, and before/after observations.

## Changes by workstream

### Context/state correctness

- P0 metadata-leak fixes and internal-reference handling hardening (fork workstream; see fork ledger for exact commit refs).

### Compression/prune correctness

- Compression/prune behavior preserved while fixing metadata leak paths; protected-output lineage handling retained.

### Hooks/commands/UI compatibility

- V1 run-mode ID injection wire transform fallback added for V1 compatibility (`8e554bd` in fork integration branch).

### Tests/build/docs

- Mock lab and validation coverage expanded in fork; package verification/checks used for release candidates.
- Fork install/rollback documentation provided in fork docs (not required in upstream runtime behavior).

## Upstream issues / PRs covered

The exact reference list submitted upstream is in the PR body (`Refs:` trailers in the commit and the "Issues/PRs addressed" section). Per-item dispositions, including deferred items with reasons, live in `docs/engineering/UPSTREAM_BACKLOG.md`.

## Compatibility / migration / rollback

- Compatibility: OpenCode V1 and V2 plugin/config layouts supported by fork validation; V1 wire fallback included.
- Migration: none expected for existing DCP config; preserve existing `dcp.jsonc`/`opencode.jsonc` settings.
- Rollback: revert the PR commit(s) or restore the previous plugin artifact/config backup.

## Evidence

- Source SHA: `5353ab9` integration tree; upstream contribution commit `e5456f9` on `dcp/upstream-pr`
- Branch: `dcp/upstream-pr` (fork-only release workflow, install docs, version bump and dependency overrides excluded)
- Targeted checks executed on the upstream-facing branch:
    - `npx tsc --noEmit` — exit 0
    - `npm test` — exit 0; 142 main tests + 8 logger tests pass
    - `npx prettier --check .` — exit 0
    - `npx tsup` — exit 0 (build succeeds)
    - `npm run check:package` (fork tree) — exit 0; tarball entries: 251
    - `npm audit --audit-level=high` — exit 0 (no high or critical findings); remaining 30 findings are moderate dev-transitive packages (`@npmcli/*`, `@opentelemetry/*`, `@opencode/plugin`, `@opentui/solid`, `ip-address`). cross-spawn (GHSA-ghv9-86vm-4v8m) and tar/ws high advisories are pinned via fork overrides, which are not part of the upstream-facing commit.
- Scoped non-live validation: V1+V2 mock lab and consolidated gates reported green in fork validation; include exact commands/logs before opening upstream PR.
- Performance: no new performance claim in this draft; include before/after metrics if measured.

## Known limitations / external blockers

- `npm audit` on a fresh upstream checkout still reports moderate dev-transitive findings in the OpenCode tooling tree (`@npmcli/*`, `@opentelemetry/*`, `@opencode/plugin`, `@opentui/solid`, `ip-address`, `gcp-metadata`). They come from dev/peer tooling rather than the packed runtime, and clearing them needs upstream dependency updates.
- Deferred backlog items (for example #647 tool-call ID reuse, #693 compaction-state semantics, #649 hot-path refactor) are documented with reasons in the ledger rather than silently dropped.

## Fork ledger

- Fork backlog/ledger: `docs/engineering/UPSTREAM_BACKLOG.md` (fork)
- Fork install/rollback notes: `docs/engineering/INSTALL.md` (fork-only operational doc; exclude from upstream behavior claims)
```

## Submission command (after verifying branch names)

```bash
gh pr create --repo Tarquinen/opencode-dynamic-context-pruning \
  --base <verified-upstream-default-branch> \
  --head LinsaFTW:<upstream-contribution-branch> \
  --title "DCP Fork: Fixed issues, Polished and improved." \
  --body-file <reviewed-pr-body.md>
```

## Checklist before opening

- [ ] Upstream contribution branch excludes fork-only package identity/release workflow/machine-specific artifacts.
- [ ] CONTRIBUTING.md and AGPL-3.0-or-later requirements reviewed; attribution preserved.
- [ ] All referenced issues/PRs and authors verified.
- [ ] Evidence includes exact SHAs, commands, exit codes, and no-live-testing disclosure.
- [ ] No secrets, private logs, or generated artifacts included.
