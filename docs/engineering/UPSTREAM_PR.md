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

| Reference                                                          | Author | Disposition | Evidence    | Notes                                                                                  |
| ------------------------------------------------------------------ | ------ | ----------- | ----------- | -------------------------------------------------------------------------------------- |
| _TBD: verify upstream issue/PR numbers and authors before opening_ | _TBD_  | Refs        | fork ledger | Populate with exact verified references; use `Fixes #N` only for fully verified fixes. |

## Compatibility / migration / rollback

- Compatibility: OpenCode V1 and V2 plugin/config layouts supported by fork validation; V1 wire fallback included.
- Migration: none expected for existing DCP config; preserve existing `dcp.jsonc`/`opencode.jsonc` settings.
- Rollback: revert the PR commit(s) or restore the previous plugin artifact/config backup.

## Evidence

- Source SHA: `8e554bd` (fork integration base for this draft; update to final upstream-contribution SHA before opening)
- Branch: `dcp/ws-release2` (fork workstream; upstream contribution branch must exclude fork-only release/identity artifacts)
- Targeted checks executed in this workstream:
    - `npm run check:package` — exit 0 (build + verify:package passed; tarball entries: 251)
    - `npm audit --audit-level=high --omit=dev` — exit 1; 0 high, 4 critical remain in peer/dev-transitive OpenCode ecosystem packages (`@opencode-ai/plugin`, `@opencode-ai/sdk`, `@opencode/util`, `cross-spawn`); not present in packed dist/runtime. tar/ws high advisories remediated via package overrides (tar 8.0.5, ws 8.23.1).
- Scoped non-live validation: V1+V2 mock lab and consolidated gates reported green in fork validation; include exact commands/logs before opening upstream PR.
- Performance: no new performance claim in this draft; include before/after metrics if measured.

## Known limitations / external blockers

- Remaining `npm audit --audit-level=high` critical findings are peer/dev-transitive in OpenCode ecosystem dependencies; they are not shipped in the packed DCP runtime artifact. Upstream dependency updates or advisory review required for a clean audit.
- Upstream issue/PR reference table must be verified against live GitHub state before submission.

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
