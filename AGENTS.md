# Repository Guidelines

## Project Structure & Module Organization

Code lives in the `memy` package under `src/memy/`. Stages are `scan.py`, `describe.py`, `embed.py`, `search.py`, and `gui.py`. `__main__.py` aggregates commands (console script `memy`); `common.py` handles configuration, SQLite, and embeddings; `collection.py` holds GUI-independent collection browsing and deletion. `gui.py` is the only module importing `dearpygui`, which is the optional `gui` extra. Each stage exposes `add_arguments(parser)`, `run(args, cfg)`, and `main(argv=None)`.

`i18n.py` loads GUI translations: English is the source language, other languages live in `src/memy/locale/<lang>.po` and are compiled to the `.mo` format in memory at startup (no `.mo` files on disk). Select one with `[gui] language` or `memy gui --language`. After changing GUI strings, run `scripts/update_translations.sh` (needs GNU gettext) and translate new or fuzzy entries. Wrap user-visible strings in `_()`/`ngettext()`/`pgettext()` with `str.format` placeholders (f-strings cannot be extracted); use `N_()` for module-level constants and translate them where shown. Never use `_` as a throwaway variable in modules that import it. Modes and collection filters are internal ids; widgets show translated labels.

`src/memy/schema.sql` defines storage; `src/memy/description_schema.json` defines model output. Both are package data found next to the modules. Prompts live in `src/memy/prompts/`, comparison queries in `sql/`, tooling in `scripts/`, and images in configured `image_dir`. Architecture and historical notes are included below; check implementation claims against code and schemas.

## Build, Test, and Development Commands

1. `uv sync --locked --extra gui` — install dependencies without changing `uv.lock`; requires Python 3.12+. Drop `--extra gui` for a headless install without Dear PyGui.
2. Create `config.test.toml` from `config.example.toml`; set separate test database/image paths and backend settings.
3. `uv run memy all --config config.test.toml --limit 1` — scan everything in the sample directory; cap describe and embed independently.
4. `uv run memy search --config config.test.toml "widening the belt"` — print matching paths.
5. `uv run memy gui --config config.test.toml` — open the GUI.
6. `ruff format .` followed by `ruff check .` — required after Python edits. Ruff must be available separately; `uv sync` does not install it.

## Coding Style & Naming Conventions

Use four-space indentation, `snake_case` functions/modules, `UPPER_SNAKE_CASE` constants, and type hints. Prefer small functions and stdlib; ask before adding dependencies. HTTP calls use `urllib`.

Search descriptions using `bge-m3` and FTS; preserve resumability and stored work. For prompt changes, read [src/memy/prompts/guidelines.md](src/memy/prompts/guidelines.md), preserve the `vcodex1-master` baseline, and create versioned candidates. Bump `prompt_version` when changing the schema.

## Testing Guidelines

No automated suite or coverage target is committed. Follow [TESTING.md](TESTING.md) on copied images; verify repeat runs, retries, duplicates, and affected GUI behavior. Exclude prompt-example hash prefixes `045f3bf5`, `0be81bf3`, `b8bbfce6`, and `6e7aa3c5` from quality comparisons.

GUI deletion and background embedding are implemented despite older deferred-feature notes. GUI embedding uses the newest successful description across configurations; CLI embedding uses the active config with search's fallback order. Memes hold multiple index entries (descriptions) and vectors (embedding models) side by side.

## Library API

External projects import memy as a library (for example as an editable path
dependency without the `gui` extra). These functions are the stable API; any
change to their signature or behavior requires a note in the commit message:

1. `memy.common.load_config(path) -> dict` — relative `db_path`, `image_dir`,
   `[describe].codex_profile` and `[gui].theme` resolve against the config file's directory after
   `~` expansion; `exclude_paths` stays relative to `image_dir`.
2. `memy.common.connect(db_path, *, check_same_thread=True) -> sqlite3.Connection`
3. `memy.search.search(con, embed_cfg, query, top_n, *, embedding_weight=0.5, variant=None, exact=False) -> list[str]`
4. `memy.search.search_with_hashes(con, embed_cfg, query, top_n, *, embedding_weight=0.5, variant=None, exact=False) -> list[tuple[str, str]]`

`embed_cfg["model"]` selects which embedding model's vectors are searched.
`variant` (`{model, prompt_version, effort_level}`, e.g. `cfg["describe"]`)
picks one description per meme with fallback; `None` searches every indexed
description, scoring a meme by its best one.

Everything else may change freely. Library functions must not print, call
`sys.exit`, or read `sys.argv`; those belong to `run()`/`main()`. Library code
must not depend on the current working directory: find data files next to the
package and resolve config paths through `load_config`.

## Commit & Pull Request Guidelines

Use concise imperative subjects; history also uses `docs:` and `gui:` prefixes. Keep commits focused. PRs should explain behavior and validation, link relevant issues, and show screenshots for GUI changes.

## Configuration & Data Safety

Describe supports `openai` HTTP, `claude-code-cli`, `codex-cli`, and `opencode-cli`; configure embeddings independently. The default local setup uses Ollama with `qwen3-vl:8b` and `bge-m3`; CLI backends require authenticated clients. FFmpeg handles animations and videos; optional `[transcribe]` sends video audio to an ASR service. Keep credentials, databases, and personal images uncommitted. Deletion requires confirmation. File deletion/move code must verify SHA-256 immediately before acting and preserve records on filesystem failure.

## Architecture and Project Notes

> **Status: exploration phase.** Nothing here is settled — schema, prompt, model
> choices, RRF constants, and even the core "describe-then-embed" approach are all
> subject to change once we see how they behave on real data. Treat decisions
> below as the current best guess, not fixed requirements. If something looks
> wrong or a better alternative appears mid-task, surface it instead of silently
> working around it. Prefer small, throwaway-friendly code over premature
> hardening; we will rewrite freely.

Local semantic search over a personal meme collection. The user types a description
("mem z poszerzaniem paska"), a usage context ("reakcja na coś głupiego, co powiedział kolega"),
or loose keywords ("harry potter, little shits") and gets matching meme files back.

## Stage → file mapping

One module per stage in `src/memy/`, named after the stage:

- `scan.py` — Stage 1 scan & dedup
- `describe.py` — Stage 2 describe (VLM)
- `embed.py` — Stage 3 embed (bge-m3 plus optional extra embedding models)
- `search.py` — Stage 4 search (hybrid vec + FTS, RRF fusion); importable as `search()`
- `gui.py` — Stage 5 Dear PyGui GUI wrapping stage 4 (`gui` extra: `dearpygui`)
- `collection.py` — GUI-independent collection listing, filters and deletion
- `common.py` — shared plumbing: `load_config`, `connect`, `request_embedding`
- `__main__.py` — CLI: `uv run memy <stage> [flags]`; `all` runs
  scan→describe→embed in order

Every stage module exposes the same trio, which is what makes both entry points
work off one implementation:

- `add_arguments(parser)` — registers the stage's flags (including `--config`)
- `run(args, cfg)` — does the work against a parsed namespace + loaded config
- `main(argv=None)` — standalone entry point; `uv run python -m memy.describe …` still works

`__main__.py` hangs each module's `add_arguments`/`run` off a subparser; `gui` is
imported lazily there so headless stages never pay for `dearpygui`. Without the
`gui` extra, `memy gui` exits with a hint to run `uv sync --extra gui`.

`schema.sql` is executed by `common.connect(..., init_schema=True)`, which the
scan stage and `all` pass (idempotent `CREATE ... IF NOT EXISTS`); every other
stage expects the schema to already exist. `all` calls the `run` function of
each stage in order and accepts their combined flags. Shared flags such as
`--limit` and `--model` apply to both relevant stages.

Two more data files in the package, easy to confuse: `schema.sql` is the SQLite
DDL above, while `description_schema.json` is the JSON Schema for the VLM's
output, loaded by `describe.py` and sent to the model on both backends.

## Core architectural principle

**Do not search images directly (no CLIP).** Instead: a VLM generates a structured
text description of each meme once, at indexing time, and all search happens over
those descriptions. Reasons:

- Memes are text-centric; queries are in Polish while meme text is often English.
- Queries like "reaction to a dumb take" describe *usage context*, not visual
  content. That context must be inferred at indexing time and materialized in the
  description — embedding models only compare texts, they don't reason at query time.

## Runtime and backend constraints

- Default setup runs locally through Ollama's OpenAI-compatible endpoint
  (`http://localhost:11434/v1`). Description backends also support remote HTTP
  providers and authenticated Claude Code, Codex and OpenCode CLIs; configure
  description and embedding backends independently. HTTP providers must support
  the OpenAI-compatible request format; native provider APIs are not interchangeable.
- Queries are Polish and English; meme text is Polish and English. Use a
  multilingual embedding model: `bge-m3`.
- Python, managed with `uv`. Dependencies: `sqlite-vec`, `imagehash`, `Pillow`,
  plus `dearpygui` for the GUI only. Nothing else without asking. No SDK for the LLM APIs — talk to the
  Ollama/Anthropic OpenAI-compatible endpoints with stdlib `urllib`.

## Data model

Single SQLite database. SQLite is the job queue, the metadata store, and the
search index all at once. Canonical DDL lives in `schema.sql`; the summary below
tracks intent, not the exact CREATE statements.

```sql
CREATE TABLE memes (
    hash                    TEXT PRIMARY KEY,           -- sha256 of file contents
    path                    TEXT NOT NULL,              -- primary physical copy on disk
    phash                   TEXT NOT NULL,              -- perceptual hash (dedup)
    perceptual_duplicate_of TEXT REFERENCES memes(hash) -- phash group representative; NULL = representative
);

-- One row per describe attempt. A single meme can have many rows: different
-- (model, prompt_version, effort_level) combos live side by side so we can A/B
-- prompts and models without throwing away prior work.
CREATE TABLE descriptions (
    id               INTEGER PRIMARY KEY AUTOINCREMENT,
    hash             TEXT NOT NULL REFERENCES memes(hash),
    description_json TEXT,                              -- raw VLM output; NULL when failed
    prompt_version   TEXT NOT NULL,                     -- matches prompts/<name>.txt
    model            TEXT NOT NULL,                     -- VLM model that produced this row
    effort_level     TEXT,                              -- reasoning_effort passed to the API; NULL = not sent
    status           TEXT NOT NULL                      -- 'described' | 'failed_describe'
        CHECK (status IN ('described', 'failed_describe')),
    error            TEXT,                              -- error message when failed
    created_at       TEXT NOT NULL DEFAULT (datetime('now'))
);
-- Uniqueness on the full config tuple; NULL effort collapses via IFNULL so
-- re-runs with the same (model, prompt, no-effort) are still deduplicated.
CREATE UNIQUE INDEX descriptions_config_idx
    ON descriptions(hash, model, prompt_version, IFNULL(effort_level, ''));

-- One row per description indexed for a meme (many variants per meme). The
-- description's (model, prompt_version, effort_level) is copied for provenance.
CREATE TABLE index_entries (
    id INTEGER PRIMARY KEY AUTOINCREMENT,   -- = entries_fts rowid
    hash TEXT NOT NULL REFERENCES memes(hash),  -- meme it indexes
    source_hash TEXT NOT NULL,              -- != hash: inherited after a deletion
    description_id INTEGER NOT NULL,        -- descriptions.id
    model TEXT NOT NULL, prompt_version TEXT NOT NULL, effort_level TEXT,
    text_version TEXT NOT NULL,             -- embed.TEXT_VERSION
    text_sha256 TEXT NOT NULL               -- of the embedded text
);
CREATE VIRTUAL TABLE entries_fts USING fts5(
    transcription, keywords, template,
    tokenize = "unicode61 remove_diacritics 2"          -- Polish diacritics fold to ASCII
);
-- One vector per (entry, embedding model); dims may differ between models.
CREATE TABLE embeddings (
    entry_id INTEGER REFERENCES index_entries(id) ON DELETE CASCADE,
    embed_model TEXT NOT NULL, dims INTEGER NOT NULL, embedding BLOB NOT NULL,
    PRIMARY KEY (entry_id, embed_model)
);
```

Vectors are plain float32 BLOBs ranked with sqlite-vec's `vec_distance_l2`
(brute force, like vec0; ~7000 vectors search in well under a second), which
allows per-model dimensions and arbitrary variant filters. Databases from the
single-vector era (`memes_vec`, `memes_fts`) have those tables dropped by
`common.connect`: they never recorded which description or embedding model
produced a vector. The next `embed` run rebuilds the index.

Status lives on `descriptions`, not on `memes`. A meme's pipeline position is
derived, not stored:

- **scanned** = active row in `memes`, no row in `descriptions` yet (for the active
  config).
- **described** = at least one `descriptions` row with `status='described'`.
- **embedded** = at least one `index_entries` row with an `embeddings` vector.
- **archived** = row in `memes` with no matching row in `meme_files` and an empty
  `path`; descriptions remain, but vector and FTS entries are removed.
- **failed_describe** = `descriptions` row with `status='failed_describe'` for
  the active config; `--retry-failed` re-picks these.

There is no `failed_embed` state yet — embed errors are transient (Ollama being
Ollama) and re-running `embed` re-picks any selected description missing an
entry or a vector from a configured embedding model.

`perceptual_duplicate_of` is orthogonal to describe/embed progress:

- It's a similarity annotation recomputed from stored `phash` values, independent
  of any describe/embed work.
- Every pipeline query and every search query filters for an active path and
  `perceptual_duplicate_of IS NULL`. Non-representatives keep their
  `descriptions` rows (invested work is preserved) but don't advance or appear
  in results, and re-enter automatically if they flip back to representative.
- GUI duplicate browsing is an exception: it reads all members of a group,
  including non-representatives, regardless of describe/embed progress.

Design intent behind this schema — preserve these properties:

- File hash as primary key on `memes` → incremental indexing for free (re-runs
  skip known files).
- Raw VLM JSON stored verbatim → re-embedding never requires re-describing
  (describing costs minutes/money; embedding costs seconds).
- `descriptions` as a separate table with `(hash, model, prompt_version,
  effort_level)` uniqueness → prompt tweaks, model swaps, and effort-level
  experiments accumulate side by side. Re-runs of `describe` with the same
  config are no-ops; changing any part of the config produces a new row without
  clobbering the old one. Cross-config comparison is a simple SQL query.
- `prompt_version` as TEXT matching `prompts/<name>.txt` → prompts are versioned
  as files, not integers; the DB references the same names a human sees on disk.
- `perceptual_duplicate_of` orthogonal to describe/embed → the phash threshold
  can be tuned freely at any time; regrouping just rewrites this column across
  every row (cheap, uses stored `phash`). Rows that flip from representative to
  duplicate silently drop out of queries; rows that flip the other way re-enter
  at whatever progress their `descriptions` / index state already reflects.
  Exact duplicates (same sha256) share metadata by the PK, with every physical
  path recorded in `meme_files`; this column is only
  for phash-similar near-duplicates, which can include false positives — the
  column name reflects that.

## Pipeline stages

Each stage is a separate CLI entry point. All stages are idempotent and resumable.

### Stage 1 — scan & dedup (`scan`)

Two sub-passes, both idempotent, run one after the other in a single `scan`
invocation:

1. **Ingest.** Walk a configured directory of images (jpg/png/webp/gif) and
   videos (mp4/webm/mkv/mov/m4v). For each new file (unknown sha256): compute
   sha256 + perceptual hash (`imagehash`; videos hash their middle frame, which
   FFmpeg extracts — unreadable videos are skipped like broken images),
   insert into `memes` with `perceptual_duplicate_of=NULL`. Every physical
   path is recorded in `meme_files(path PRIMARY KEY, hash REFERENCES memes(hash)
   ON DELETE CASCADE)`, including identical copies. A path whose content changes
   is reassigned to the new hash. Existing databases seed this table from
   `memes.path` once when upgrading; another scan discovers the previously
   unrecorded copies.
   Known content skips phash calculation. The first discovered copy becomes the
   primary path; keep it while it remains tracked and its content matches the
   hash. Otherwise select the first matching known copy ordered by
   absolute path. All identical copies share one description per config and one
   embedding; normal describe uses the primary path, while `--path` accepts any
   recorded copy. After the walk, paths under the configured `image_dir` that
   were not seen or whose contents changed are removed from `meme_files`. If no
   copy remains, vector and FTS entries are removed, while the `memes` row and
   descriptions stay for reuse when the content reappears. No `descriptions`
   rows are created here — a fresh mem is "scanned" by virtue of having no
   matching `descriptions` row for the active config.
2. **Regroup.** Recompute perceptual-duplicate groupings across **active** rows
   (not just newly inserted ones) using stored `phash` values: near-duplicates
   share a group when phash Hamming distance ≤ threshold (`phash_threshold` in
   the TOML, currently 8). Pick one representative per group (leave its
   `perceptual_duplicate_of` NULL), set `perceptual_duplicate_of` on the rest to
   the representative's hash. Rep-selection prefers the row with the most
   invested pipeline work: `embedded` (any vector in `embeddings`) > any successful
   `descriptions` row > nothing, ties broken by hash. That way already-done
   describe/embed work is never orphaned by a regroup. Rows that flip in or out
   of representative silently drop from / re-enter the pipeline; nothing on the
   `descriptions` or index side is touched.

Two useful flags: `--regroup-only` skips ingest and just re-runs the grouping
pass (cheap; useful when tuning `phash_threshold`); `--prune-missing` also
checks stored paths outside the current `image_dir` and removes missing or
replaced copies. Ingest runs before pruning so newly discovered surviving copies
preserve descriptions.

No GPU needed. Since regroup only reads `phash`, tuning the threshold on the M1
sample is cheap — re-run `scan --regroup-only`, look at the dedup stats, adjust.

### Stage 2 — describe (`describe`)

For each mem with `perceptual_duplicate_of IS NULL` that has no `descriptions`
row for the current `(model, prompt_version, effort_level)` tuple: send the
image to the VLM, insert a `descriptions` row with `status='described'` and the
raw JSON. Failures insert a `status='failed_describe'` row with the exception
message in `error` (and `description_json = NULL`). Skip logic uses `NOT EXISTS`
against `descriptions` filtered by the same tuple — `IS` handles the NULL
`effort_level` case correctly. `INSERT OR REPLACE` on the unique config index
means retrying a failed row overwrites the old failure cleanly.

- Default backend: Ollama, model `qwen3-vl:8b` (configurable). The exact same
  script runs against `api.anthropic.com` or xAI by swapping `base_url` +
  `api_key` + `model` — no provider-specific code paths.
- Config: `[describe]` block with `base_url`, `api_key`, `model`,
  `prompt_version` (name of a file in `prompts/`, e.g. `"v1"`), and optional
  `effort_level` (`"none" | "low" | "medium" | "high"` — sent as
  `reasoning_effort`; omit for providers that don't support it).
- Second backend, `backend = "claude-code-cli"` (default `"openai"` is the HTTP path
  above): instead of POSTing to `base_url`, spawn the local `claude --print
  --input-format stream-json --output-format stream-json --verbose` CLI, so the run is billed against the Claude Code
  subscription and needs no `api_key`/`base_url`. `model` goes to `--model`,
  `effort_level` to `--effort` (`low | medium | high | xhigh | max`), the image
  is passed directly as a base64 PNG content block on stdin without source paths
  or file tools, and the schema goes in via `--json-schema` — the CLI's stand-in for
  `response_format`, which binds a `StructuredOutput` tool to the schema,
  validates the model's call against it and returns the parsed object as
  `structured_output` in the result envelope. Cheap way to A/B a frontier model
  against Ollama/xAI without an API key; the remaining tradeoff is the CLI's own
  system prompt in context. `--safe-mode` keeps `CLAUDE.md`, skills, plugins,
  hooks and MCP out of the subprocess while leaving OAuth intact. Temporary cwd,
  `--tools ""`, `--permission-mode dontAsk`, `--strict-mcp-config` and denied
  `mcp__*` leave only `StructuredOutput`; no shell, file, web or agent tools.
  The final JSONL `result` supplies the existing envelope. Checked with CLI 2.1.294
  and a local fake endpoint, including inline images and the actual tool list.
- Third backend, `backend = "codex-cli"`: `codex exec` with attached PNGs
  (stills max side 1440; selected animation frames at native resolution), `--output-schema` and
  `--output-last-message`. Existing CLI login supplies authentication; config
  `model` and optional `effort_level` select model/reasoning. Requires modern
  CLI flags (tool restrictions checked against 0.164.0). Temporary cwd,
  read-only sandbox, user config/rules and AGENTS.md disabled, plus shell/web,
  hooks/apps/plugins, host skill discovery, agents/goals, browser/computer use,
  image generation, local-image reading and question/plan tools disabled.
  Images are attached directly; a local fake endpoint verified `tools: []`.
  These restrictions apply to model tools; the CLI itself still authenticates,
  logs sessions and contacts its model endpoint. Managed policy
  and additional environment/tool instructions may still apply. The versioned
  `prompts/<prompt_version>.txt` is copied verbatim to a temporary file passed via
  `model_instructions_file`, replacing the built-in main model instructions.
  Stdin carries only the per-meme request and animation frame order/timestamps.
  `config.codex.toml` uses `prompt_version = "vcodex1-master"`. Session logging
  is enabled for auditing (no `--ephemeral`).
  A temporary schema adds `additionalProperties: false` and drops unsupported
  `uniqueItems`; local validation enforces the canonical contract. Raw final
  JSON is preserved. Process failures/incomplete runs abort without
  writing a row (including quota errors); re-run resumes. Unlike Claude, no
  automatic quota wait without a verified typed discriminator. Invalid final
  descriptions, timeouts and unreadable images are per-image failures: record
  `failed_describe`, continue the queue, and retry with `--retry-failed`. Backend is
  not part of the description uniqueness tuple.
  Optional `[describe].codex_profile` is a profile TOML path. `common.load_config`
  imports model/model_reasoning_effort defaults and only the selected provider's
  inert connection settings (merged with its sibling config.toml). Explicit
  config and CLI model/effort overrides win; embed gets the same resolved tuple.
  User permissions, instructions, hooks and tools remain ignored. Provider
  helpers are rejected. Literal bearer/header credentials travel via environment
  variables, outside argv. `config.deepseek.toml` uses a local OpenRouter
  Codex profile; one real DeepSeek V4.1 Flash/high image succeeded. Local CLI wire
  verification confirmed tools: [], image, schema and effort. The separate
  `codex.deepseek-models.json` catalog enables the native CLI's none/low/high/max
  effort selector and preserves its default instructions (0.164.0). The meme
  adapter does not import that catalog or its instructions.
- Fourth backend, `backend = "opencode-cli"`: OpenCode V2 `run --standalone
  --format json` (checked against 2.1.3), PNG attachments with Codex's sizing
  rules, model `provider/model` and optional effort as `#variant`. Existing
  OpenCode login supplies authentication; `base_url`/`api_key` are unused.
  Each image has temporary cwd and matching PWD, isolated OPENCODE_CONFIG_DIR
  and XDG_CONFIG_HOME (no ~/.config/opencode); inherited OPENCODE_CONFIG and
  OPENCODE_CLI_CONFIG_CONTENT are removed. Project config/AGENTS.md discovery
  is disabled, all agent permissions are denied, with an additional `tool.use`
  deny policy. MCP, skills and external plugins are blocked; only
  built-in agent/provider/image/policy/catalog modules and provider authentication/routing
  are enabled. The prompt is the agent system instruction, with the canonical
  schema in the request; JSON is validated locally. A local provider confirmed
  `tools: []` and both attached images. CLI-owned authentication, session storage
  and network access remain; these flags are not an OS sandbox. Global custom
  provider definitions are not loaded, and managed settings may still apply.
  Process/error events, tool attempts and missing output stop without writing
  a row; no quota wait. Timeouts/invalid descriptions/unreadable images fail
  per-image. V2 may emit only completed text; accept valid JSON with exit 0 and
  no errors then. Native step tokens are preserved when present; count only
  explicit `total`, otherwise keep unknown usage as NULL. Config example:
  `config.opencode.toml`. Backend remains outside the uniqueness tuple.
  Remote free-tier compatibility is not established by local transport tests:
  `opencode/*-free` can reject requests with tools disabled even while normal
  OpenCode works (upstream #51241/#54744). Live 2.1.3 tests reproduced
  `provider.free-limit` with both the custom agent and native build/identity
  modules, with no tools. That discriminator alone does not prove spent quota;
  the adapter adds context and stops without a row. Keep tool restrictions.
- CLI flags: `--retry-failed` (also re-pick `failed_describe` rows — without
  it, both successes and failures count as "done"), `--limit N`, and
  `--model` / `--effort` overrides so an alternate variant can be tried without
  editing the config. `--any-effort` counts a row under the same
  `(model, prompt)` at any effort as done. `--undescribed-only` skips memes with
  any successful description, regardless of model, prompt or effort; failures
  under the active config still require `--retry-failed`. It cannot be combined
  with `--path`. `--path FILE…` is the prompt-iteration
  tool: it bypasses the queue, the duplicate filter and skip logic, and replaces
  an existing row for the same config (announcing it). `-v` prints each
  description as it lands.
- Usage limits on the `claude-code-cli` backend are not failures: a spent quota
  says nothing about the image, and a `failed_describe` row would count as done.
  Detection keys on the result envelope's typed fields (`api_error ==
  "usage_limit_reached"` or `api_error_status == 429`), never on the `result`
  text, whose wording changes between CLI releases. On a hit, no row is written,
  the loop sleeps `USAGE_LIMIT_WAIT` and re-sends the same image.
  A typed `api_error == "connection_failed"` (no network, DNS) and an
  unreachable HTTP `base_url` stop the run without writing a row.
- Enforce valid JSON output via OpenAI-compatible `response_format:
  json_schema`. Both Ollama and Anthropic-compatible endpoints honor it.
- The schema itself lives in `description_schema.json`, not in `describe.py`,
  which loads it into `SCHEMA` at import (`HUMOR_TYPES` is derived from it).
  It is data the model sees verbatim on both backends, so it belongs in a file
  a human can diff. Caveat: unlike `prompt_version`, the schema is *not*
  recorded on `descriptions` rows and is not part of `descriptions_config_idx`
  — editing it changes what a re-run produces under an unchanged config tuple,
  and `INSERT OR REPLACE` will overwrite the older-shaped row. Convention:
  bump `prompt_version` whenever the schema changes.
- Still images are downscaled to max side 1440 px (`MAX_SIDE`; JPEG, quality 90) before being sent
  as a data URL; smaller images pass through untouched. All backends share
  `prepare_description_images`: Pillow decodes GIF/WebP/APNG frames and durations,
  FFmpeg detects cuts with `scene > 0.15`; the first frame is always selected, plus
  one middle frame per shot. Without cuts, add the middle and last frame; collapse repeated selections of
  the same frame. Selected PNGs retain native resolution and are sent together in
  chronological order, with timestamps. Requires `ffmpeg` on PATH for animations;
  failures are per-image errors, never a silent first-frame fallback.
  Videos are decoded by FFmpeg directly (no Pillow): cuts use `scene > 0.3`
  (real footage scores motion above 0.15), otherwise the same shot-midpoint /
  middle-and-last selection as GIFs; more than 12 frames are thinned evenly, keeping the first.
- Video soundtracks are transcribed at the start of describe, before the
  describing model runs, when `[transcribe]` is configured (`base_url`,
  `api_key`, optional `model`/`language`; `endpoint` defaults to the
  OpenAI-style `/audio/transcriptions`, the local whisper.cpp service at
  `../asr-whisper-service` uses `/inference`). FFmpeg extracts 16 kHz mono WAV,
  the response is read as `verbose_json`, and Whisper placeholders for music
  or silence (`♪`, `*Music*`, `[...]`, "Thanks for watching"...) are dropped.
  The result is cached per content hash in `audio_transcripts` (`has_audio`,
  `text`; `''` = no recognised speech) and reused by every description config;
  delete rows to re-transcribe. The describing model gets the frames plus the
  transcript (or a note: no audio stream / no speech / audio not included), on
  every backend, and is told to append the transcript (after a blank line) to
  `transcription`, so speech is indexed through FTS and the embedding text.
  Sung lyrics (`♪`) are excluded: the model names artist and title in `scene`
  and `keywords` instead, since verbatim lyrics trip Anthropic's output filter.
  Whisper often omits `♪`, so the model is also told to skip unmarked sung text.
  If `claude-code-cli` still hits the filter (matched on result text; the
  envelope has no typed field for it), the image is retried once with the
  transcript withheld; a second block is a normal `failed_describe`.
  Descriptions made before this instruction lack it. An unreachable or
  failing ASR service stops the run without writing a row; an audio extraction
  failure is a per-image `failed_describe`. `common.connect` creates the table
  in existing databases. Temporary
  files live through the request and are then removed. `temperature=0`, `max_tokens` unset (qwen3-vl reasoning
  tokens count against the budget but not against `usage.completion_tokens`, so
  any cap silently truncates mid-CoT and returns empty content).
- The description JSON has these fields (the prompt itself is in Polish since
  the VLM reasons better in Polish about Polish memes, but the returned keys
  are English so schema/code stays one language):
  - `transcription` — all text visible in the image, verbatim (may be Polish or English)
  - `template` — meme template name if recognizable (e.g. "Distracted Boyfriend")
  - `scene` — what is visually happening
  - `the_clue` — always Polish, 2–3 sentences: the concrete trigger and how the
    punchline works (the wordplay, who the meme is aimed at, what reaction it
    goes for). This field carries most of the search quality. It replaced an
    earlier "when would you send this" field — models were consistently bad at
    it, drifting into generic filler ("humorous image expressing frustration"),
    so the field was reframed around the mechanics of the joke, which they can
    actually describe. Descriptions predating the rename were migrated to the
    new key, so the old one appears nowhere in the DB or code — only in the
    superseded `prompts/v1`, `v2` and `vgrok` files that produced those rows.
  - `keywords` — 3–16 unique tags (schema `minItems`/`maxItems`), the same
    concepts given in both Polish and English (`kobieta` + `woman`)
  - `humor_type` — 1–3 values from a closed enum in the JSON schema (the schema
    is authoritative; `cringe`, still listed by older prompts, is gone):
    `irony`, `absurd`, `dark`, `wholesome`, `relatable`,
    `situational`, `shitpost`, `savage`, `political`, `meta`, `wordplay`
    (the punchline *rests* on a rhyme, pun or double meaning). Closed list, not
    free text — a free-text field produces drifting phrasings ("ironiczny" /
    "z ironią" / "sarkastyczno-ironiczny") that dilute the signal; an enum
    stays consistent, works as an FTS tag, and later enables filters (`--typ
    dark`). Feeds into Stage 3's embedding text and the `keywords` FTS column.
    Caveat: humor classification is where a local 7B is weakest — validate on
    the M2 sample that the labels are coherent. If they're noisy, keep the
    field in the schema but drop it from the embedding text until the
    collection is re-described with a stronger model.
- Per-image commit; a single bad image must never kill a run.
- Prompts live in `prompts/<prompt_version>.txt`. Bumping `prompt_version` in
  the config produces a new `descriptions` row on next run without touching
  the old one — cross-prompt comparison is a plain SQL query.

### Stage 3 — embed (`embed`)

A meme can carry any number of indexed descriptions (one `index_entries` row
each), and each entry any number of vectors (one per embedding model). Variants
coexist; nothing is replaced except stale work.

Selection, for representatives with an active file and successful descriptions:

- default — per meme, the description search would pick for `[describe]`
  (`embed.FALLBACK_ORDER`): exact `(model, prompt_version, effort_level)`, then
  same model and prompt at another effort, then same prompt with another model,
  then anything; newest wins ties. Falling back across prompts keeps every
  described meme searchable; `--exact` search isolates one variant for A/B.
- `--all-variants` — every successful description.
- GUI **Embeduj opisane** — per meme, the newest success across all configs.

Embedding models: `[embed]` plus optional `[[embed.extra]]` tables (each needs
`model`; `base_url`/`api_key` default to `[embed]`'s). Every run embeds each
selected description with every configured model; `--embed-model NAME`
(repeatable) restricts it. Dimensions are recorded per vector, not fixed.

Build the embedding text (`template` unless it is `"unknown"`, `scene`,
`the_clue`, `transcription`, `keywords + humor_type`, joined with newlines;
template names drift between runs, so they help the vector but are unreliable
as FTS tokens, and the shared `"unknown"` would pull memes together), embed via
the OpenAI-compatible embeddings endpoint, L2-normalize the vector (L2 distance
then ranks identically to cosine; Ollama doesn't guarantee normalized output).
The entry and its `entries_fts` row (`transcription`, `keywords + humor_type`,
`template`) commit together; each model's vector commits separately, so one
failing model keeps the others' work.

Staleness: `describe` replaces a row via `INSERT OR REPLACE`, which assigns a
new `descriptions.id`. An own entry pointing at a missing id is ignored by
search and deleted at the start of the next embed run, which then indexes the
new row. Entries whose `text_version`/`text_sha256` no longer match
`embed.TEXT_VERSION`/the composed text are rebuilt. Bump `TEXT_VERSION` when
changing `embedding_text()` or `fts_fields()`.

Embed errors are logged and skipped (no `failed_embed` status stored) — they're
almost always transient endpoint issues, and re-running `embed` re-picks
anything still missing.

CLI flags: `--limit N` (descriptions), `--model` (override `[describe].model`
for selection), `--all-variants`, `--embed-model NAME`.

### Stage 4 — search (`search`)

CLI: takes a free-text query, returns top-N file paths.

1. Embed the query with the selected embedding model (`[embed]`, or
   `--embed-model NAME` from `[embed]`/`[[embed.extra]]`). That table's
   optional `query_prefix` (PolDense: `"[query]: "`) is prepended to the
   query only; descriptions are always embedded without it.
2. Select index entries: by default one per meme for the `[describe]` variant
   with the same fallback order as embed (`--desc-model`, `--prompt`,
   `--effort`, `""` = no effort, override parts of it); `--exact` keeps only
   that variant; `--all-variants` uses every entry and scores a meme by its
   best one. Only entries with a vector from the selected model count, so both
   retrievals rank the same descriptions.
3. Run two retrievals over those entries: nearest vectors (`vec_distance_l2`)
   and FTS5 `MATCH` over `entries_fts` (sanitize/escape the user query for FTS5
   syntax), each collapsed to the best entry per meme. Rows with
   `perceptual_duplicate_of IS NOT NULL` are dropped so near-duplicates don't
   clutter results.
4. Fuse with Reciprocal Rank Fusion:
   `score[id] = Σ weight / (60 + rank_in_list)` across both lists. Default equal
   weights preserve the original ranking. `search()` / `search_with_hashes()`
   accept keyword-only `embedding_weight` (0–1; default 0.5); the FTS weight is
   `1 - embedding_weight`. A zero-weight source is skipped entirely.
5. Output: top-N paths, one per line (composable with `imv`/`feh`/`xargs`),
   plus a `--show` flag that opens results in an image viewer.

### Stage 5 — GUI (`gui`)

The GUI supports finding, previewing and copying memes, inspecting description
variants, browsing the collection, reviewing duplicates, deleting files and
embedding existing descriptions. The comparison view also supports generating
and embedding a selected description variant, with a background queue; the new
entry is added next to existing ones with every configured embedding model.
GUI search uses `[embed]` and the `[describe]` variant with fallback, so a
compared variant only affects GUI results where it wins that fallback.
Scanning from the GUI remains deferred.

**Implemented in the GUI:**

In Lista, **Embeduj opisane** runs the existing embed stage in a background
thread with its own SQLite connection and progress sent to the render thread.
It fills missing vector/FTS indexes across the collection regardless of selection,
filters, prompt or model, using each representative's newest successful description
across all configurations, without preferring the active model or effort, with
every configured embedding model. CLI embedding keeps its fallback rules.
Already-indexed descriptions and non-representatives are skipped. Completion refreshes the
collection and search; errors can be retried. Deletion is blocked during the run.

- A `FTS / Embeddingi` slider sits between the shared query field and the
  `Szukaj / Lista` switch. Default 50/50 preserves the existing ranking; left
  uses FTS only, right uses embeddings only. Changes refresh search after the
  usual debounce. Hidden in Lista, with its setting retained across mode switches.
- `Szukaj / Lista` switch to the right of the slider. Search keeps
  semantic retrieval; Lista filters physical filenames/paths locally.
- Lista has a table (name, relative folder, identical-copy count including self,
  indexing state) and the shared preview. Row clicks preview; checkboxes select
  paths independently, without performing operations.
- Filters: Wszystkie, Duplikaty (expandable groups, at least two available
  physical files), Identyczne kopie, Nieopisane, Błędy. Description status uses
  the active config tuple; vector presence is reported independently.
- Each mode retains query, preview, selection and scroll; collection filters
  and expanded groups survive mode switches. The footer and F1 remain visible.
- Collection data is loaded on first opening Lista; restart after external
  scan/index changes. Missing/replaced files are excluded before counting copies.


- Videos preview their first frame (cached per content hash for the session);
  copy puts the video bytes on the clipboard, open uses `xdg-open`. Videos
  and animated GIF/WebP/APNG get small `<` / `>` buttons that step through
  exactly the frames `prepare_description_images` sends to the model,
  extracted on first click and cached for the session.
- Show the selected meme's path directly below its image, relative to the
  configured `image_dir`. Apply this in search and duplicate views. Keep the
  absolute stored path for file operations; for a file outside `image_dir`,
  show a relative path with `..` rather than dropping location information.
- From a meme, open its duplicate group: the representative plus all rows
  pointing to it, with each image available for preview and the representative
  identified. A meme with no duplicates has a clear empty state.
The selected-meme views open file lists in the main window’s left panel; clicking a path previews it in the
main pane. Copy/open actions use the previewed file and descriptions are loaded
by content hash, including for non-primary copies. `Wróć do wyniku` returns to
the originating preview in either mode. Esc closes the list. Hide missing or replaced files
and report their count. Legacy databases without `meme_files` use known paths
from `memes` until the next scan.

**Implemented deletion; moving, renaming and scanning remain deferred:**

- Moving, renaming and scanning from the GUI are deferred.
- Allow selecting one or multiple memes and deleting their files from disk,
  from Lista and its duplicate views. Search mode has no deletion controls.
  The primary use is duplicate cleanup,
  but deletion is not restricted to non-representatives. Delete only explicitly
  selected files, never an entire group implicitly.
- File context menus include "Usuń resztę z grupy": keep the clicked physical
  file and confirm the explicit list of other available group paths, including
  identical copies. All deletion actions require confirmation and recheck
  SHA-256 against the database immediately before unlinking each file.
- Reflect successful deletions in `memes`, `descriptions`, `index_entries`
  (with their FTS rows and vectors), and refresh visible results and groups. A filesystem failure
  must be reported for that file and must not discard its database records.
  Regroup remaining rows after deletion, using the existing representative
  selection rules; preserve all work belonging to surviving memes. If the last
  copy of an indexed member is deleted and the remaining group has no vector,
  re-point all its index entries (vectors, FTS text, provenance; `source_hash`
  keeps the deleted meme) to an available surviving member before removing its
  database row. Preserve group membership across the entire batch.
  This retains group searchability without inference; the inherited index is
  based on the deleted similar image, not a new description of the survivor.
  Do not overwrite a survivor's existing index or copy description rows between
  different content hashes. Deletion does not itself run model inference.

Here, a duplicate group means the existing perceptual-similarity annotation;
it may contain false positives, so users choose which files to remove.
Exact copies share one `memes` row but retain all scanned paths in `meme_files`.
The GUI exposes these physical copies too, including groups containing
only identical copies. Group sizes count physical files. Selecting a copy for
deletion removes only that path; retain shared metadata and indexes while another
copy survives. The primary path and the perceptual group representative are
separate choices. Files not yet scanned cannot be listed.

Full indexing remains a CLI operation. This extension does not add tagging, image
editing, folder watching or a web UI.

## Historical build order and evaluation workflow

1. **M1:** schema + Stage 1. Verify on the real collection; report dedup stats.
2. **M2:** Stage 2 on a ~30-meme sample only. This is a prompt-iteration loop:
   descriptions get read by a human, prompt gets adjusted, a new
   `prompts/<name>.txt` is added, `prompt_version` in config points at it. Also
   run the same sample against Anthropic / xAI for comparison — since
   `descriptions` keys on `(model, prompt_version, effort_level)`, alternate
   runs accumulate side by side rather than overwriting each other.
3. **M3:** Stages 3 + 4 on the sample. End-to-end search over 30 memes. Quality
   gate: the example queries from the top of this file return sensible results.
4. **M4:** full indexing run (this can take hours — must be resumable), then
   iterate.

All quality decisions (prompt wording, what goes into the embedding text, RRF
constant, FTS weighting) are made on the sample, never on the full run.

**Memes quoted inside the prompt are burned as evaluation samples.** These
memes from the collection appear in `prompts/` verbatim, so any model
describing them is copying the prompt rather than reasoning, and their
descriptions look good for reasons that do not generalise. Their collection
paths are kept out of the repository, in the git-ignored `burned.md`, when present:

- `045f3bf5` — the Cowboy Bebop line in the `scene`
  bullet's `Dobrze:` example; present since `vgrok3`
- `0be81bf3` — the whole of example 3; `vgrok4` only
- `b8bbfce6` — the whole of example 1;
  `vgrok4` only (the original example 1, a rugby image macro, was not from
  the collection)

Also exclude `6e7aa3c5`, as required by the current testing guidelines above.
Exclude all four prefixes when comparing prompt versions. Examples teach prompt
conventions but cannot serve as independent evaluation samples.

## Explicitly out of scope for now

Do not build these unless asked: web UI, reranker (bge-reranker / LLM rerank),
OCR fallback (Tesseract), watch-mode/daemon, thumbnails, tagging UI. If one seems
genuinely needed, propose it first.

## Conventions

- Before every destructive operation or file move, always recompute the file's
  SHA-256 and verify that it matches the hash recorded in the database. On a
  mismatch or an unreadable file, abort the operation for that file, report the
  error, and preserve its database records.
- Config in a single TOML file (paths, Ollama base_url, model names, thresholds).
- Small, boring, readable code. Standard library where possible.
- Print progress with counts (`described 142/3801, 3 failed`) — runs are long.
- Never re-do work that is already recorded in the DB.
- After editing Python, run `ruff format .` and `ruff check .` and fix what they flag.

## Commands

- Run a stage: `uv run memy <stage> [--config config.toml] [stage-specific flags]`
  (or the module directly: `uv run python -m memy.scan --regroup-only`)
- Full incremental pipeline: `uv run memy all` (scan → describe → embed)
- Search: `uv run memy search "your query" [-n 20] [--show]`
- GUI: `uv run memy gui`
- Lint/format after edits: `ruff format . && ruff check .`
- Re-describe a single meme while iterating on a prompt:
  `uv run memy describe --path memes/foo.jpg -v`
- Alternate configs sit next to `config.toml` (e.g. `config.opus.toml`: the
  `claude-code-cli` backend writing into the same DB); pick one with `--config`.
- Ad-hoc comparison queries live in `sql/` and run as
  `sqlite3 memes.db < sql/<name>.sql`.

There is no test suite. Behaviour is checked by running a stage on the sample
(`--limit N`, `--path`) and reading the output.

Config lives in `config.toml` (copy from `config.example.toml`). `[describe]` and
`[embed]` blocks each carry their own `base_url` / `api_key` / `model` — swap
`[describe]` to point at Anthropic/xAI without touching the embed side.
