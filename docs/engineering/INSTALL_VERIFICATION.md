# Install Procedure Verification

Record of verified fork tarball installs on OpenCode `v2.4.3` (Linux, Node `v24.16.0`).

## Artifact

| Release                   | URL                                                                                                                                    | SHA256                                                             | Source SHA                                   |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ | -------------------------------------------- |
| 3.2.2-fork.1 (current)    | built from this tree; publish with the `v3.2.2-fork.1` release tag and record the published `.tgz.sha256` here                         | publish time                                                       | `887ffde` merge base, plus upstream `v3.2.2` |
| 3.2.1-fork.5              | `https://github.com/linsaftw/opencode-dynamic-context-pruning/releases/download/v3.2.1-fork.5/tarquinen-opencode-dcp-3.2.1-fork.5.tgz` | `f9e60869499ad52709c9ec397c9bbbc10e77c083b35a325d2510380de7bf7336` | `3bcde5f`                                    |
| 3.2.1-fork.4              | `https://github.com/linsaftw/opencode-dynamic-context-pruning/releases/download/v3.2.1-fork.4/tarquinen-opencode-dcp-3.2.1-fork.4.tgz` | see the published `.tgz.sha256`                                    | `54a2172`                                    |
| 3.2.1-fork.3              | `https://github.com/linsaftw/opencode-dynamic-context-pruning/releases/download/v3.2.1-fork.3/tarquinen-opencode-dcp-3.2.1-fork.3.tgz` | `940b12c89a17cf5cbe911a932a65e1859f124f9688924b4d79456e309d8ea373` | `d4b6a988027978881207410644eabfbb49503012`   |
| 3.2.1-fork.1 (superseded) | `https://github.com/linsaftw/opencode-dynamic-context-pruning/releases/download/v3.2.1-fork.1/tarquinen-opencode-dcp-3.2.1-fork.1.tgz` | `59f9ac2ac255810d35ea84c772bedeb0a753fdfb4f677fd9943428b2d2acd9f2` | `eff1d132c7c02204810be08fd49ea7cc27291333`   |

Each release publishes a `.tgz` and a `.tgz.sha256`; `sha256sum -c` printed `OK` for both.

## Install

The tarball must be installed into a package directory, because OpenCode loads plugins from a directory:

```bash
mkdir -p ~/.local/share/opencode-dcp/install
cd ~/.local/share/opencode-dcp/install
[ -f package.json ] || printf '{\n  "name": "dcp-local-install",\n  "private": true\n}\n' > package.json
npm install --no-audit --no-fund ./tarquinen-opencode-dcp-<version>.tgz
```

Results:

- `npm install` succeeded (`added 33 packages`, later `changed 1 package` on upgrade).
- Installed `package.json` version matched the release (`3.2.1-fork.1`, `3.2.1-fork.4`, then `3.2.1-fork.5`).
- `dist/index.js` contains `installV1WireTransform` (2 occurrences) and `bodyHasDcpMarkers`, confirming the shipped build carries the fork's V1 wire code.
- The installed `dist/index.js` is byte-identical to the `dist/index.js` inside the published tarball.
- Install path: `~/.local/share/opencode-dcp/install/node_modules/@tarquinen/opencode-dcp`.

A bare extraction of the tarball is not sufficient: importing it fails with `Cannot find package '@opencode-ai/plugin'`.

## Configuration

`~/.config/opencode/opencode.json` uses the `plugins` key with a `file://` **directory** URL:

```jsonc
"plugins": ["file:///home/linsaftw/.local/share/opencode-dcp/install/node_modules/@tarquinen/opencode-dcp"]
```

A `file://` path to a `.tgz` is rejected with `configured plugin path must be a directory`, so only the unpacked directory form works. The existing `mcp` block and the deprecated `plugin` entry were left untouched.

## Smoke test

```bash
cd /tmp && timeout 120 opencode run --format json "Reply with exactly: FORK5_OK"
```

Exit code `0`; the returned text part was `FORK5_OK` (`reason: stop`), confirming the plugin loads in the request path without breaking normal runs. Earlier releases returned `FORK4_OK`, `FORK3_OK`, `FORK2_OK`, and `ADJACENCY_CHECK` with the same procedure.

## Load evidence

OpenCode logged the plugin load:

```text
msg="loading plugin" id=/home/linsaftw/.local/share/opencode-dcp/install/node_modules/@tarquinen/opencode-dcp entrypoint=file:///home/linsaftw/.local/share/opencode-dcp/install/node_modules/@tarquinen/opencode-dcp/dist/index.js
```

DCP session state is written under `~/.local/share/opencode/storage/plugin/dcp/`. The live session file records the active compression block, run counters, and stats, and `lastUpdated` advances on activity, so the plugin is executing hooks, not only loading.

## Auto-update safety

`lib/update.ts` cannot overwrite this install: `updateRemoveDir` requires a `node_modules` sibling whose directory name encodes an auto-updatable spec (`latest`, `^`, `~`), and the wrapper here is a plain `install/` directory with a `dcp-local-install` package name. The plugin also refuses to update itself when it detects a local git checkout. Upgrades are therefore explicit: re-run `npm install` with the new verified tarball.

## Rollback (exercised)

```bash
cp -a "$BACKUP_DIR"/opencode.json* "$HOME/.config/opencode/" 2>/dev/null || true
cp -a "$BACKUP_DIR"/dcp.json* "$HOME/.config/opencode/" 2>/dev/null || true
rm -rf ~/.local/share/opencode-dcp/install
```

Exercised on this host: setting `"plugins": ["@tarquinen/opencode-dcp@latest"]` and running a smoke request returned `ROLLBACK_OK`; restoring the directory form returned `RESTORED_OK`, with the `mcp` and `plugin` entries still intact. A full pre-install config copy is kept at `~/.config/opencode.bak-dcp-fork-20261202`.

## Known limitations

- V1 plugin API is not installed on this host; only the V2 path was exercised here. V1 behavior is covered by the scoped non-live Docker lab (`scripts/lab.mjs`).
- `opencode plugin add <pkg>` requires a registry package and cannot install a local tarball.
- `debug` is `false` in `dcp.jsonc`, so the DCP file logger does not create `~/.config/opencode/logs/dcp/`; enable debug to get per-call diagnostics.

See [INSTALL.md](INSTALL.md) for the full backup/install/smoke/rollback sequence.
