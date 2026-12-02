# Install and Rollback (DCP Fork)

This document covers installing a verified DCP fork artifact into OpenCode, smoke-testing it, and rolling back safely. It preserves existing OpenCode configuration and does not relax permissions.

## Scope

- Applies to OpenCode V1 and V2 plugin/config layouts.
- Installs from a verified GitHub Release asset or a locally packed tarball (`npm pack` output).
- Does not publish to npm and does not require upstream package identity changes.

## 1. Detect OpenCode configuration

Check the active config locations before changing anything:

```bash
# Global config (common)
ls -la ~/.config/opencode/opencode.json ~/.config/opencode/opencode.jsonc 2>/dev/null || true
ls -la ~/.config/opencode/dcp.json ~/.config/opencode/dcp.jsonc 2>/dev/null || true

# Project config (if installing per project)
ls -la .opencode/opencode.json .opencode/opencode.jsonc 2>/dev/null || true
ls -la .opencode/dcp.json .opencode/dcp.jsonc 2>/dev/null || true
```

OpenCode may use `opencode.json` or `opencode.jsonc`. DCP uses `dcp.jsonc`/`dcp.json` (global: `~/.config/opencode/dcp.jsonc`, project override: `.opencode/dcp.jsonc`).

Record the effective config path you will edit:

```bash
export OC_CONFIG="$HOME/.config/opencode/opencode.jsonc"   # adjust if using .json or project config
export DCP_CONFIG="$HOME/.config/opencode/dcp.jsonc"      # adjust if needed
```

## 2. Back up existing config and state

Create timestamped backups before any edit. Keep backups outside the install target. Back up exact affected config files and original DCP references; preserve comments, permissions, and unrelated keys. Use JSONC-aware targeted edits, not destructive config replacement.

```bash
export BACKUP_DIR="$HOME/.config/opencode/backups/dcp-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$BACKUP_DIR"

# Back up OpenCode config(s)
for f in \
  "$HOME/.config/opencode/opencode.json" \
  "$HOME/.config/opencode/opencode.jsonc" \
  "$HOME/.config/opencode/dcp.json" \
  "$HOME/.config/opencode/dcp.jsonc" \
  ".opencode/opencode.json" \
  ".opencode/opencode.jsonc" \
  ".opencode/dcp.json" \
  ".opencode/dcp.jsonc"; do
  [ -f "$f" ] && cp -a "$f" "$BACKUP_DIR/"
done

# Optional: back up DCP persisted state (if present)
[ -d "$HOME/.local/share/opencode/dcp" ] && cp -a "$HOME/.local/share/opencode/dcp" "$BACKUP_DIR/dcp-state"

ls -la "$BACKUP_DIR"
```

Verify backups are readable and non-empty before proceeding.

## 3. Obtain a verified artifact

### Option A: GitHub Release asset (preferred)

1. Download the release tarball and checksum from the fork GitHub Release.
2. Verify checksum:

```bash
export ARTIFACT="tarquinen-opencode-dcp-<version>.tgz"   # adjust filename
export CHECKSUM="$ARTIFACT.sha256"

sha256sum -c "$CHECKSUM"
```

The command must report `OK`. Do not install if checksum verification fails.

3. Verify the release/tag SHA in GitHub matches the intended commit.

### Option B: Local packed artifact

From a verified fork checkout:

```bash
npm ci --legacy-peer-deps
npm run check:package
npm test
npm pack
sha256sum tarquinen-opencode-dcp-*.tgz > tarquinen-opencode-dcp-<version>.tgz.sha256
```

Use the generated `.tgz` only after checks pass. Record the exact source SHA:

```bash
git rev-parse HEAD
```

## 4. Install the artifact

Install the verified tarball into a persistent, version-specific path (not a temporary worktree). Keep the previous artifact available for rollback. Do not use a moving untested branch or stale cache. Verify version/SHA/checksum before activating.

Install the verified tarball as a local package reference. Do not overwrite unrelated config keys.

### OpenCode V2 config syntax

In `opencode.jsonc`, add or update the `plugin` entry to point at the local tarball path:

```jsonc
{
  "plugin": [
    "file:///absolute/path/to/tarquinen-opencode-dcp-<version>.tgz"
  ]
}
```

If you already have plugins configured, append the file URL to the existing `plugin` array; preserve all other entries and settings.

### OpenCode V1 config syntax

V1 uses the same `plugin` array in `opencode.json`/`opencode.jsonc` for local plugin packages. Use the same `file:///absolute/path/...tgz` form and preserve existing entries. If your V1 setup uses a different plugin loading mechanism, keep that mechanism and only replace the DCP artifact path/version.

### DCP config

Keep existing `dcp.jsonc` settings. Only change DCP settings when required for smoke testing, and record any temporary change in the backup directory.

## 5. Smoke test

Run a minimal non-destructive smoke test:

```bash
# Confirm OpenCode starts and loads config
opencode --version

# If available in your environment, run a mock/local validation command used by the fork
# (do not run live provider inference as a smoke test)
```

In an OpenCode session:

1. Confirm DCP loads without startup errors.
2. Confirm `/dcp` or configured DCP commands are available (as applicable to your mode).
3. Confirm a simple tool call/compression flow behaves normally.
4. Confirm no unexpected permission prompts or config rewrites occurred.

Record: artifact path, checksum, source SHA/tag, config path, OpenCode version/mode, and smoke result.

## 6. Rollback

If smoke/activation fails, restore from backup immediately.

```bash
# Restore config files
cp -a "$BACKUP_DIR"/opencode.json* "$HOME/.config/opencode/" 2>/dev/null || true
cp -a "$BACKUP_DIR"/dcp.json* "$HOME/.config/opencode/" 2>/dev/null || true

# Restore project config if used
cp -a "$BACKUP_DIR"/.opencode/* .opencode/ 2>/dev/null || true

# Optional: restore DCP state
if [ -d "$BACKUP_DIR/dcp-state" ]; then
  rm -rf "$HOME/.local/share/opencode/dcp"
  cp -a "$BACKUP_DIR/dcp-state" "$HOME/.local/share/opencode/dcp"
fi
```

After rollback:

1. Verify OpenCode starts with prior config.
2. Verify prior plugin behavior is restored.
3. Do not leave a partially installed artifact referenced by config.
4. Keep the failed artifact and logs for diagnosis; fix candidate before retrying.

## Safety notes

- Preserve existing user settings, permissions, and unrelated plugins.
- Do not use destructive cache/config wipes.
- Do not install artifacts with missing or mismatched checksums.
- Do not claim live/provider validation unless it was actually run.
