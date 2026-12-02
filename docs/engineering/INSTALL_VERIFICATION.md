# Install Procedure Verification

Record of a from-scratch verification of the fork tarball install procedure on OpenCode `v2.4.3`.

## Artifact

- URL: `https://github.com/linsaftw/opencode-dynamic-context-pruning/releases/download/v3.2.1-fork.1/tarquinen-opencode-dcp-3.2.1-fork.1.tgz`
- SHA256: `59f9ac2ac255810d35ea84c772bedeb0a753fdfb4f677fd9943428b2d2acd9f2` (matched the published `.sha256` with `sha256sum -c`, output `OK`)
- Source SHA: `eff1d132c7c02204810be08fd49ea7cc27291333`

## Install

The tarball was verified and installed with the documented directory procedure:

```bash
mkdir -p ~/.local/share/opencode-dcp/install
cd ~/.local/share/opencode-dcp/install
[ -f package.json ] || printf '{\n  "name": "dcp-local-install",\n  "private": true\n}\n' > package.json
npm install --no-audit --no-fund ./tarquinen-opencode-dcp-3.2.1-fork.1.tgz
```

Result: `added 33 packages`. The same procedure was repeated in a clean temporary directory (`/tmp/opencode/dcp-install-verify`) from scratch.

Checks after install:

- Installed `package.json` version: `3.2.1-fork.1`
- `dist/index.js` contains `installV1WireTransform` (2 occurrences)
- Install path: `~/.local/share/opencode-dcp/install/node_modules/@tarquinen/opencode-dcp`

## Configuration

`~/.config/opencode/opencode.json` uses the `plugins` key with a `file://` **directory** URL:

```jsonc
"plugins": ["file:///home/linsaftw/.local/share/opencode-dcp/install/node_modules/@tarquinen/opencode-dcp"]
```

A `file://` path to a `.tgz` is rejected (`configured plugin path must be a directory`), so only the unpacked directory form works.

## Smoke test

OpenCode version: `v2.4.3`.

```bash
timeout 120 opencode run --format json "Reply with exactly: INSTALL_DOC_OK"
```

Exit code `0`; the returned text part was `INSTALL_DOC_OK`.

## Load evidence

OpenCode logged the plugin load:

```text
msg="loading plugin" id=/home/linsaftw/.local/share/opencode-dcp/install/node_modules/@tarquinen/opencode-dcp entrypoint=file:///home/linsaftw/.local/share/opencode-dcp/install/node_modules/@tarquinen/opencode-dcp/dist/index.js
```

DCP session state files are written under `~/.local/share/opencode/storage/plugin/dcp/`.

## Known limitations

- V1 plugin API is not installed on this host; only the V2 path was exercised.
- `opencode plugin add <pkg>` requires a registry package and cannot install a local tarball.

## Rollback

```bash
cp -a "$BACKUP_DIR"/opencode.json* "$HOME/.config/opencode/" 2>/dev/null || true
cp -a "$BACKUP_DIR"/dcp.json* "$HOME/.config/opencode/" 2>/dev/null || true
rm -rf ~/.local/share/opencode-dcp/install
```

See [INSTALL.md](INSTALL.md) for the full backup/rollback sequence.
