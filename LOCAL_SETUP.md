# Local setup on this workstation (2026-12-19)

Upstream (read-only): `origin` → <https://github.com/Einsia/InsightPro>
Fork (push): `fork` → <https://github.com/yhbcode000/InsightPro>

```bash
git remote -v
# origin  ... (fetch only; push URL disabled)
# fork    ... (fetch + push)
git config remote.pushDefault fork   # plain `git push` goes to the fork
```

## Line endings (first-time clone on Windows)

The release hashes in `system/*/release.json` are computed over LF bytes. A Windows
checkout with `core.autocrlf=true` rewrites ~500 tracked text files to CRLF and every
`check` fails with `Frozen input changed`.

```bash
git config core.autocrlf false
git config core.eol lf
# if the worktree is already smudged: normalize, then refresh the index
python - <<'PY'
import subprocess
files = subprocess.run(['git','ls-files','-z'], capture_output=True).stdout.split(b'\0')
bin_ext = ('.db','.parquet','.png','.jpg','.pdf','.zst','.gz','.whl','.zip','.ico','.gif')
for f in files:
    if not f: continue
    p = f.decode('utf-8','surrogateescape')
    if p.lower().endswith(bin_ext): continue
    b = open(p,'rb').read()
    if b'\r\n' in b: open(p,'wb').write(b.replace(b'\r\n', b'\n'))
PY
git add -A && git reset   # clears stale stat entries; worktree matches HEAD
```

`git status` may report every file as modified until this `git add -A && git reset` pass;
compare `git hash-object <path>` with `git rev-parse HEAD:<path>` before believing it.

## Runtime: WSL (the runtime is Linux-only)

`system/runtime/cli.py` imports `fcntl`; generation also expects `bubblewrap` and the
Codex / Claude CLIs. On this host that means WSL `Ubuntu-24.04`:

```bash
wsl -d Ubuntu-24.04 -- bash -lc '
sudo apt-get install -y python3.12-venv bubblewrap
python3 -m venv ~/.venvs/insightpro
~/.venvs/insightpro/bin/pip install -r requirements.txt huggingface_hub zstandard
mkdir -p ~/.npm-global && npm config set prefix ~/.npm-global
npm i -g @openai/codex @anthropic-ai/claude-code   # run WITHOUT sudo: sudo drops the proxy env
'
```

`sudo npm` hangs on this host because the proxy variables (`HTTP(S)_PROXY=127.0.0.1:7897`)
are stripped by sudo; install into `~/.npm-global` as the user instead and put
`$HOME/.npm-global/bin` on `PATH`.

## InsightPro database (complete release, 4.0 GB)

```bash
hf download Einsia/InsightPro --repo-type dataset --local-dir .state/insightpro --max-workers 8
cd .state/insightpro && sha256sum -c SHA256SUMS   # 17/17 ok
```

Contents: `snapshot/library.db` (2.68 GB, FTS5), `snapshot/api_index.db` (661 MB),
`snapshot/domains.json`, `data/*.parquet`, `api/`, `serve.py`.
Counts: 856 domains · 256,227 papers · 53,301 insights · 51,858 problems.

### serve.py needs a Windows fix (patch attached)

`serve.py::prepare` backs up the index into a temp file and then `os.replace`s it while
the destination SQLite connection is still open. Linux allows that; Windows raises
`WinError 32` and the temp file then blocks every later run. Fix = close both
connections before the replace; see `patches/serve-py-windows.patch`.

Start the read-only API:

```bash
cd .state/insightpro && python serve.py --port 8895
curl -s http://127.0.0.1:8895/api/v1/stats
```

`.env` points the project at it: `INSIGHTPRO_API_BASE_URL=http://127.0.0.1:8895`
(the public service remains `https://insightpro-api.einsia.ai`).

## Svalbard vault (IdeaScientist baseline)

```bash
HF_HUB_DISABLE_XET=1 HF_HUB_DOWNLOAD_TIMEOUT=30 hf download Jerry999/SvalbardIdeaVault \
  --repo-type dataset --local-dir .state/svalbard --max-workers 6
```

- Payload is **6.58 GB / 33 files** (`usedStorage` on the Hub reports 13.3 GB because it counts
  repository history; the tree API total matches 6.58 GB).
- Throughput lesson: 2 workers stalled at ~0.5 MB/s with intermittent `peer closed connection`;
  six workers plus `HF_HUB_DISABLE_XET=1` and a 30 s timeout held ~7.8 MB/s (finished in ~30 min).

Build the vault DB and index:

```bash
export PYTHONPATH="$PWD/baselines/ideascientist/source:$PWD/baselines/runtime"
python baselines/ideascientist/source/scripts/import_hf_vault.py --dataset .state/svalbard --db .state/idea_vault.db --split test
python -m ideascientist.serving.technique_index --db .state/idea_vault.db --out .state/technique_index.db
python -m ideascientist.serving.vault_api --db .state/idea_vault.db --index .state/technique_index.db --host 127.0.0.1 --port 8901
```

Current state: `test` split imported (272 records), index renamed to
`.state/technique_index.test-272.db`; **vault_api is offline while `--split all` rewrites the DB** — it
rereads `idea_vault.db` by path while caching index IDs, so serving during the import pairs
test-split IDs with unrelated rows. Restart only after the import finishes and a fresh index is
built as `.state/technique_index.full.db`. The API was live on
`http://127.0.0.1:8901/health` (`indexed_papers: 272`).

**Full corpus import is not done.** `records/corpus` holds 2,669,631 papers; measured import
rate is ~2.3k records/min on this host (22k records in 9.5 min, DB ~0.6 GB at that point), so
the full `--split all` import is a ~19 h, tens-of-GB job. Run it overnight when the baseline
is actually needed; `--split test` is enough for wiring and for `check`.

Only one `hf download` may touch `.state/svalbard` at a time: a second process waits forever
on `.cache/huggingface/*.lock` and the directory size stops growing.

## Checks

```bash
export PATH=$HOME/.npm-global/bin:$PATH
set -a; . ./.env; set +a
export INSIGHTPRO_CODEX_RAW_BIN=$(which codex) INSIGHTPRO_CLAUDE_RAW_BIN=$(which claude)
for s in single-full single-api multi-full multi-api; do
  python system/run.py "$s" check
done
```

All four report `"ok": true`, `model_calls: 0`. `single-full prepare --domains agent-memory
--out runs/single-full-smoke` prepares five sessions with no model call.

## Not configured here

`OPENAI_API_KEY` / `ANTHROPIC_*` are empty in `.env`; `run` (generation and judging) will
fail until real credentials and an endpoint equal to `INSIGHTPRO_GENERATION_BASE_URL` are
filled in. `OPENALEX_API_KEY` is likewise empty (needed by CoI only). No credential was
copied from another project into this repository.

## Full-import closeout is automated and gated

`.state/post_import.sh` (WSL, detached) waits for the importer, then verifies instead of assuming success:

1. the importer log must contain `processed 2,669,631 records into .state/idea_vault.db` (the grouped format, not `2669631`);
2. `technique_index` must exit 0 and write a non-empty `.state/technique_index.full.db`;
3. `COUNT(*) FROM techniques_meta` in the index must equal `COUNT(*) FROM papers` in the vault;
4. only then is `vault_api` started on 8901 and `/health` logged.

Any failed gate exits without starting the API and leaves the reason in `.state/post_import.log`.
