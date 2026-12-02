# Upstream PR Draft

## Title

```text
DCP Fork: Fixed issues, Polished and improved.
```

## Body Template

```md
## Summary

This PR packages a set of verified DCP fixes and quality improvements from the LinsaFTW fork.

### P0 root cause and fix

- **Root cause:** DCP reminder/reference metadata could leak into model-visible or persisted conversation content in specific paths, causing metadata spam/protocol corruption risk while still needing compression features intact.
- **Fix:** Keep DCP reference/reminder handling internal to DCP processing, avoid persisting/injecting leaked metadata into canonical/provider-visible content, and preserve compression/pruning behavior.
- **Verification:** <list exact tests/checks, SHAs, and observed before/after behavior>

## Changes by workstream

### Context/state correctness
- <commit/PR refs, issue refs, disposition>

### Compression/prune correctness
- <commit/PR refs, issue refs, disposition>

### Hooks/commands/UI compatibility
- <commit/PR refs, issue refs, disposition>

### Tests/build/docs
- <commit/PR refs, issue refs, disposition>

## Upstream issues / PRs covered

| Reference | Author | Disposition | Evidence | Notes |
|---|---|---|---|---|
| #... | @... | Fixes/Refs | <commit/test> | <partial/duplicate/answered details> |

Use `Fixes #N` only for fully verified fixes. Use `Refs #N` for related, partial, duplicate, or answered items.

## Compatibility / migration / rollback

- Compatibility notes: <OpenCode V1/V2, config, behavior changes>
- Migration: <none or explicit steps>
- Rollback: <revert commit/restore previous plugin artifact/config backup>

## Evidence

- Source SHA: `<sha>`
- Branch: `<branch>`
- Tests: `<exact commands, counts, exit codes>`
- Build/package: `<commands, exit codes>`
- Security/audit: `<command, result>`
- Scoped non-live validation: `<OpenCode versions/modes, mock HTTP/WS/UI, no live provider inference>`
- Performance: `<before/after metrics, method>`

## Known limitations / external blockers

- <explicit limitations>
- <external blockers, if any>

## Fork ledger

- Fork backlog/ledger: <link to docs/engineering/UPSTREAM_BACKLOG.md or fork ledger>
- Release/install notes (fork-only): <link if useful; exclude fork-only release workflow/package identity from upstream branch>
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
