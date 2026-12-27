# @hf-pi/fff

A [pi](https://github.com/badlogic/pi-mono) extension that replaces the built-in `find` and `grep` tools with [FFF](https://github.com/dmtrKovalenko/fff) — a Rust-native, SIMD-accelerated file finder with built-in memory.

## What it does

| Built-in tool                     | pi-fff replacement                          | Improvement                                                    |
| --------------------------------- | ------------------------------------------- | -------------------------------------------------------------- |
| `find` (spawns `fd`)              | `find` (FFF `fileSearch`)                   | Fuzzy matching, frecency ranking, git-aware, pre-indexed       |
| `grep` (spawns `rg`)              | `grep` (FFF `grep`)                         | SIMD-accelerated, frecency-ordered, mmap-cached, no subprocess |
| `@` file autocomplete (fd-backed) | `@` file autocomplete (FFF-backed, default) | Fuzzy ranking from FFF index/frecency                          |

### Key advantages over built-in tools

- **No subprocess spawning** — FFF is a Rust native library called through the Node binding. No `fd`/`rg` process per call.
- **Pre-indexed** — files are indexed in the background at session start. Searches are instant.
- **Frecency ranking** — files you access often rank higher. Learns across sessions.
- **Query history** — remembers which files were selected for which queries. Combo boost.
- **Git-aware** — modified/staged/untracked files are boosted in results.
- **Smart case** — case-insensitive when query is all lowercase, case-sensitive otherwise.
- **Fuzzy file search** — `find` uses fuzzy matching, not glob-only. Typo-tolerant. Glob patterns such as `*.rs` skip weak-match sampling.
- **Cursor pagination** — `grep` and `find` return a cursor when another page is available.

## Install

Requirements:

- pi

### Install as a pi package

**Via npm (recommended):**

```bash
pi install npm:@hf-pi/fff
```

Project-local install:

```bash
pi install -l npm:@hf-pi/fff
```

**Via git:**

```bash
pi install git:github.com/hei-f/fff
```

Pin to a release:

```bash
pi install git:github.com/hei-f/fff@pi-fff-v0.0.1
```

The `pi-fff-v<version>` tag is created by this fork's release process.

### Local development / manual install

```bash
git clone https://github.com/hei-f/fff.git
cd fff/packages/pi-fff
npm install
```

Then add to your pi `settings.json`:

```json
{
  "extensions": ["/path/to/fff/packages/pi-fff/src/index.ts"]
}
```

Or test directly:

```bash
pi -e /path/to/fff/packages/pi-fff/src/index.ts
```

After install, this extension registers FFF-powered `grep` and `find` tools that override pi's built-in ones.

## Native dependencies

The Bun and Node SDK bindings live under `vendor/fff-bun/` and `vendor/fff-node/`. The SDK looks for a bundled native library before trying a platform package. This checkout contains the macOS arm64 library. Check the contents of your install before assuming it includes a binary for your platform.

For a local Windows x64 installation with the Node binding, run `npm install --no-save @ff-labs/fff-bin-win32-x64@0.11.0` from this package directory if the DLL is missing. This combination was tested with Pi 1.12.0 and `ffi-rs` 1.3.7.

Android / Termux is not supported: on those platforms `grep` and `find` fail with a missing-native-library error (known limitation).

## Tools

On Windows, workspace-external paths support drive roots, mixed separators, `..\` and `~\`. The extension reuses an auxiliary index only when its root covers the requested path.

Both tools share the same constraint syntax: `path` (include), `exclude` (noise), and `cursor` (pagination). Directory-style `exclude` segments (e.g. `test/`) are probed as exact directories against the picker root of the current search — not the whole index — whenever results are returned: a misspelled or absent directory surfaces a hint in the output instead of failing silently. An existing but empty directory still counts as present. Segments written as `~/…` or absolute paths are not judged and never hint. Three known limitations apply: (1) the probe is scoped to the picker root, so reusing a wider-coverage picker can miss a hint — it never produces a hint for a directory that does exist; (2) directory matching is case-insensitive in the native layer while the probe is case-sensitive, so a segment that differs from a real directory only in letter case may still surface a hint — check the letter case; (3) a `~/…` segment never matches in the native layer (real paths contain no `~`), so that exclusion has no effect and the probe treats it as undecidable and stays silent, deliberately preferring a missed hint over a wrong one.

### `grep`

Search file contents. Smart case, auto-detects regex vs literal, git-aware.

`caseSensitive: true` forces strict matching: zero exact hits return no matches directly, without a fuzzy suggestion. In smart-case mode, a zero-hit literal query falls back to fuzzy and surfaces the best approximate hits.

Parameters:

- `pattern` — search text or regex
- `path` — directory/file constraint (e.g. `src/`, `*.ts`)
- `exclude` — exclude paths (comma/space-separated or array; leading `!` optional, e.g. `test/,*.min.js`)
- `caseSensitive` — force case-sensitive matching (default: smart case)
- `context` — context lines around matches
- `limit` — matches per page, default 20, maximum 50. Context lines do not count toward this limit.
- `cursor` — reuse the returned token with the same query and filters in this session. Keep the same limit or omit it.

Narrow a broad search before requesting more pages. To continue, pass back the cursor shown below the matches. A single file can span multiple pages, including past match 200. The extension fetches no further pages automatically. The count in `details.totalMatched` covers the displayed page only.

For a page inside a file, the extension repeats the native search from the current batch and checks a digest of previously returned matches. Deep paging costs more work. The index is live, so restart the search after edits or ranking changes. Expired or incompatible cursors and detected prefix changes require a fresh search. The session retains up to 200 grep cursors without retaining match text.

### `find`

Fuzzy file name search. Frecency-ranked. Matches the whole repo-relative path, not just the filename.

Weak fuzzy matches show up to five files per page. Glob patterns use the normal page limit. Narrow broad searches first. Each cursor resumes after the last displayed file. Restart after index or ranking changes because offsets refer to the live list.

Parameters:

- `pattern` — fuzzy query (e.g. `main.ts`, `src/ config`)
- `path` — directory/file constraint (e.g. `src/`, `*.ts`)
- `exclude` — exclude paths (comma/space-separated or array; leading `!` optional, e.g. `test/,*.min.js`)
- `limit` — results per page, default 30, maximum 50.
- `cursor` — use the same pattern in this session. Omit `path`, `exclude` and `limit` to reuse them, or repeat their values. The session retains the latest 200 find cursors. Restart without a cursor if it expires or the query changes.

## Commands

- `/fff-health` — show FFF status (indexed files, git info, frecency/history DB status)
- `/fff-rescan` — trigger a file rescan

## How it works

The extension works in a single fixed mode: it always registers `grep` and `find` tools that replace pi's built-ins after install, and activates them when a session starts. There is no mode to configure or switch.

## Configuration

For persistent global configuration, create `pi-fff.json` in pi's agent directory (`~/.pi/agent/pi-fff.json` by default; `PI_CODING_AGENT_DIR` is respected):

```json
{
  "$schema": "https://raw.githubusercontent.com/hei-f/fff/main/packages/pi-fff/pi-fff.schema.json",
  "frecencyDbPath": "/path/to/frecency",
  "historyDbPath": "/path/to/history",
  "enableFsRootScanning": false,
  "enableHomeDirScanning": true,
  "warnOnHomeDirScan": true,
  "followSymlinks": true
}
```

All fields are optional:

| Field                   | Type             | Default           |
| ----------------------- | ---------------- | ----------------- |
| `$schema`               | non-empty string | none              |
| `frecencyDbPath`        | non-empty string | See [Data](#data) |
| `historyDbPath`         | non-empty string | See [Data](#data) |
| `enableFsRootScanning`  | boolean          | `false`           |
| `enableHomeDirScanning` | boolean          | `true`            |
| `warnOnHomeDirScan`     | boolean          | `true`            |
| `followSymlinks`        | boolean          | `true`            |

Starting a session in a directory the config opts out of indexing (`$HOME` with `enableHomeDirScanning: false`, `/` with `enableFsRootScanning: false`) disables FFF search for that session: pi unconditionally activates extension tools, so the extension removes `grep`/`find` from the active tool set and notifies the user once with the reason and how to enable indexing.

CLI flags take precedence over environment variables, which take precedence over this file. A missing file is ignored. Malformed JSON, unknown fields, and invalid values stop the extension from loading and report the file path and error.

The file is global only.

## Flags

- `--fff-frecency-db <path>` — path to frecency database (also: `FFF_FRECENCY_DB` env). Optional; see [Data](#data) for the default.
- `--fff-history-db <path>` — path to query history database (also: `FFF_HISTORY_DB` env). Optional; see [Data](#data) for the default.
- `--fff-enable-root-scan` — allow indexing when launched from `/` (also: `FFF_ENABLE_ROOT_SCAN=1` env). FFF refuses to init at the filesystem root by default.
- `--fff-enable-home-scan` — index the home directory when launched from `$HOME` (also: `FFF_ENABLE_HOME_SCAN` env). Enabled by default. Disable with `--fff-enable-home-scan=false` or `FFF_ENABLE_HOME_SCAN=0` if your `$HOME` contains huge trees (toolchains, kernel sources, build outputs) that make the background index run for a long time. When launched from `$HOME` with this enabled, pi shows a warning that the whole home tree is being indexed.
- `--fff-warn-home-scan` — show the warning notification when `$HOME` is indexed (also: `FFF_WARN_HOME_SCAN` env). Enabled by default. Disable with `--fff-warn-home-scan=false`, `FFF_WARN_HOME_SCAN=0`, or `"warnOnHomeDirScan": false` in `pi-fff.json`. Indexing and the footer status are unaffected.
- `--fff-follow-symlinks` — index through directory symlinks (also: `FFF_FOLLOW_SYMLINKS` env, or `"followSymlinks"` in `pi-fff.json`). Enabled by default: trees that reach their real files through links — a git worktree whose `docs/` links back to the main checkout, or a stowed dotfiles layout — would otherwise be missing from `@`-mentions and from find/grep with no visible sign. Disable with `--fff-follow-symlinks=false` or `FFF_FOLLOW_SYMLINKS=0` to keep the walk inside the real tree, which is worth doing when a linked target pulls in a large tree outside the workspace. Symlink cycles are detected and broken by the walker.

## Data

FFF uses two LMDB databases:

- frecency database - file access frequency/recency, used to rank results
- history database - query-to-file selection history

Each path is resolved independently, in this order:

1. CLI flag — `--fff-frecency-db` / `--fff-history-db`
2. Env var — `FFF_FRECENCY_DB` / `FFF_HISTORY_DB`
3. Global config — `frecencyDbPath` / `historyDbPath`
4. An existing [fff.nvim](https://github.com/dmtrKovalenko/fff.nvim) database, so pi reuses the frecency you built up in your editor:
   - frecency: `$XDG_CACHE_HOME/nvim/fff_nvim`
   - history: `$XDG_DATA_HOME/nvim/fff_queries`
   - `XDG_CACHE_HOME` defaults to `~/.cache` and `XDG_DATA_HOME` to `~/.local/share`; on Windows both fall back under `%LOCALAPPDATA%\nvim-data`. Only directories count — a plain file at those paths is ignored.
5. pi-local directory, created on demand — `$PI_CODING_AGENT_DIR/fff/{frecency,history}`, defaulting to `~/.pi/agent/fff/{frecency,history}`

The extension only reads these databases; it never records the agent's own searches into your Neovim history. If a database cannot be opened, the finder starts without persistence and pi shows a warning instead of failing.

No project files are uploaded anywhere by this extension. It runs locally and only uses the configured LLM through pi itself.

## Security

- No shell execution
- No network calls in the extension code
- No telemetry
- No credential handling beyond whatever pi and your configured model provider already do
- Search state is stored locally under `~/.pi/agent/fff/`
