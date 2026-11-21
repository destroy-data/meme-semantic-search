# Meme Semantic Search

### WIP

Find a meme in your own collection by describing what you remember: the scene,
the punchline, a quote, or a situation where you would use it. Queries can be in
Polish or English, even when the text in the meme is in the other language.
Results point to your original image files; the desktop GUI adds previews,
collection browsing and duplicate management.

![Meme Semantic Search desktop GUI](screenshot.png)

## How it works

The project searches text descriptions of memes. At indexing time, a vision
model reads each image and records its visible text, scene, recognizable template,
keywords and an explanation of the joke. That explanation matters: “wordplay on
a dead dad” describes how a meme works, which is hard to recover from visual
similarity alone.

Descriptions are then converted into embeddings: numerical representations used
to compare their meaning with your query. Search combines this semantic matching
with full-text search (FTS), which helps with quotes, names and exact words.
There is no vision-model call for each search.

1. **Descriptions can use a remote model.** Choose an OpenAI-compatible HTTP
   service or an authenticated Claude Code, Codex or OpenCode CLI. A local vision
   model through Ollama is also supported, but is optional. A CLI running on your
   computer can still send images to a remote service; billing and usage limits
   follow its provider and login method.
2. **Embeddings and search stay local.** The intended setup uses Ollama with
   multilingual `bge-m3` to embed both saved descriptions and search queries.
   Metadata, saved descriptions and search indexes live in a local SQLite file.
   After indexing, searching needs the local embedding service, without another
   call to the description provider.
3. **Expensive work is saved.** Describing a large collection can take hours and
   cost money with a paid provider. Completed descriptions are kept, so a later
   embedding run can reuse them without sending the images again. Normal repeat
   runs skip completed work and fill gaps.
4. **Duplicates share work.** Identical files share descriptions and an index.
   Visually similar images are grouped, and only one representative per group
   is described and included in search. You can still browse all scanned files
   in the GUI. Similarity grouping is approximate and can group different memes.

Search quality depends on the description: if the vision model misreads a quote
or misses the joke, semantic search can miss it too. Animated images are described
using selected frames, so not every moment of an animation is examined.

## Getting started

Run commands from the project directory. You need Python 3.12+, `uv`, and Ollama
for local embeddings. Install `ffmpeg` (with `ffprobe`) on `PATH` to describe
animated GIF/WebP/APNG files and to scan and describe videos
(mp4/webm/mkv/mov/m4v). Videos are described from selected frames; with an
optional `[transcribe]` block (see `config.example.toml`) their speech is
transcribed by a Whisper-style service and given to the model too. CLI description backends additionally need their respective
client installed and logged in.

```sh
uv sync --locked --extra gui   # drop --extra gui for a headless install
ollama pull bge-m3
cp config.example.toml config.toml
```

Make sure Ollama is running. Edit `config.toml` before indexing:

1. Set `image_dir` to the folder containing your memes. Subdirectories are
   scanned too.
2. Optionally set `exclude_paths` to files or directories relative to `image_dir`:

   ```toml
   image_dir = "/path/to/memes"
   exclude_paths = ["private", "drafts/unused.png"]
   ```

   A directory entry excludes everything beneath it. Absolute paths and `..`
   are rejected. The next scan removes excluded paths from `meme_files`. If no
   copy remains, its descriptions are kept for a future reappearance, while its
   search indexes are removed. Archived rows in `memes` retain their hash and
   description but have an empty `path`.
3. Set `db_path` to the SQLite file where the collection and its indexes will
   be stored. It is created on the first scan. Relative `db_path`, `image_dir`
   and `[describe].codex_profile` resolve against the config file's directory
   (after `~` expansion), so commands work from any directory.
4. Configure `[describe]` using one of the options below. The example file
   defaults to a local `qwen3-vl:8b`; that model is only needed if you keep the
   local description setup (`ollama pull qwen3-vl:8b`).
5. Keep `[embed]` pointing at local Ollama:

```toml
[embed]
base_url = "http://localhost:11434/v1"
api_key = "ollama"
model = "bge-m3"
```

Keep the database as well as your images when backing up the collection: it
contains the descriptions you have already generated. Configuration files can
contain provider credentials; keep those private.

### Choosing a description backend

`[describe]` is independent of `[embed]`. Changing the description provider
does not require moving embeddings or search to that provider.

For an **OpenAI-compatible HTTP service**, set its URL, credentials and a
vision-capable model in `[describe]`. The service must support structured JSON
output using `response_format: json_schema`.

```toml
[describe]
backend = "openai"
base_url = "https://your-provider.example/v1"
api_key = "YOUR_API_KEY"
model = "YOUR_VISION_MODEL"
prompt_version = "vcodex1-master"
```

Replace the placeholder URL, key and model with your provider's values. Add
`effort_level` only if the model supports it. For local Ollama descriptions, use
the connection and model from `config.example.toml` instead.

For a **CLI backend**, select the client and a vision-capable model available
through your account. For example, a Codex description section is:

```toml
[describe]
backend = "codex-cli"
model = "YOUR_VISION_MODEL"
prompt_version = "vcodex1-master"
# effort_level = "low" # optional; depends on the model
```

| Backend | What to configure |
|---|---|
| `claude-code-cli` | A model available through your logged-in `claude` client. |
| `codex-cli` | A model available through your logged-in `codex` client. Optional `codex_profile` imports provider connection settings and model/effort defaults from a profile file; see `config.deepseek.toml`. |
| `opencode-cli` | OpenCode V2 and a model in `provider/model` form. Optional `effort_level` selects a variant; do not also put a variant in `model`. |

CLI backends use their own authentication; `[describe].base_url` and `api_key`
are unused. The adapters restrict model tools and send the prepared images and
description instructions. Check one image before starting a full collection:

```sh
uv run memy scan
uv run memy describe --limit 1
uv run memy embed --limit 1
uv run memy gui
```

`scan` scans the entire folder and groups duplicates. `--limit 1` applies only
to the selected `describe` or `embed` stage. Inspect the result in the GUI.
To print a description, run `uv run memy describe --limit 1 -v`;
already completed descriptions are skipped.

## Indexing and searching

Build or update the collection with:

```sh
uv run memy all
```

`all` runs `scan`, `describe`, and `embed` in that order. You can also run each
stage separately. `scan` finds files and groups duplicates; `describe` generates
missing descriptions; `embed` builds missing search indexes. Completed work is
saved incrementally, so an interrupted run can be resumed with the same command.
You can combine stages in the desired order, putting their flags after the stage
names: `uv run memy scan embed --config config.test.toml --limit 1` scans
files and embeds saved descriptions without generating new descriptions.
Shared flags apply to every selected stage that accepts them.
`all` accepts their flags: `--regroup-only` and `--prune-missing` affect scanning;
`--path`, `--undescribed-only`, `--shuffle`, `--any-effort`, `--effort`, and `-v` affect
describing. `--model` selects the model for describing and embedding, while
`--limit` caps describing and embedding separately. `--path` selects descriptions
to generate; embedding still processes all eligible descriptions.

Search from the terminal or open the GUI:

```sh
uv run memy search "mem z poszerzaniem paska"
uv run memy search "harry potter" --show
uv run memy gui
```

CLI search prints one matching path per line. `-n` / `--top` changes the number
of results. `--show` opens them in an installed viewer (`imv`, `feh`, `nsxiv` or
`loupe`). Try describing the punchline or intended reaction when a literal scene
description does not find the meme.
The GUI is in English by default; switch to Polish with `[gui] language = "pl"`
in the config or `uv run memy gui --language pl`.

To change the GUI's colors, point `[gui] theme` at a TOML theme file. Names are
Dear PyGui's `mvThemeCol_` and `mvStyleVar_` constants without the prefix;
anything left out keeps the default dark theme:

```toml
[colors]   # "#RRGGBB" or "#RRGGBBAA"
WindowBg = "#A89058"
Text = "#3A1A00"
Button = "#C0A870"

[styles]   # a number or [x, y]
FrameRounding = 0
FramePadding = [4, 3]

[app]      # memy's own text colors
key = "#6B2020"   # shortcut keys and description field names
hint = "#70532D"  # hints and status text
```

Every command accepts `--config FILE` after its name; the default is
`config.toml`. For example:

```sh
uv run memy all --config config.test.toml --limit 1
uv run memy describe --config config.test.toml --limit 1
uv run memy search --config config.test.toml "widening the belt"
```

## Using the desktop GUI

1. **Search** searches as you type and previews the selected result. The
   FTS/embedding slider (labelled with the embedding share, e.g. `50% emb.`) balances exact words against semantic similarity;
   it starts with equal weights. Fully left uses only full-text search and does
   not need the embedding service. Fully right uses only embeddings.
2. **List** browses all scanned physical files, including those without a
   description or embedding. Its text field filters filenames and paths locally.
   Filters include **All**, **Duplicates**, **Identical copies**,
   **Undescribed** and **Errors**. Description states refer to the active
   model/prompt/effort settings; the separate “indexed” marker indicates an
   existing search vector, possibly from another description variant.
3. **Preview and descriptions.** Select a file to view it and inspect its saved
   description variants. You can copy the image or its path and open it in an
   external viewer. F1 shows keyboard shortcuts. Switching between Search and
   List preserves their queries and selections. Drag the vertical divider
   between the list and preview to resize them in either mode, including
   duplicate lists. Each mode remembers its width until the app closes;
   F11 temporarily expands the preview to the full width.
4. **Compare descriptions.** Open the **Compare** view beside **Search** and
   **List**, or use **Compare descriptions** on a selected meme. Each column filters
   model, prompt and reasoning effort independently. **Any** accepts any
   value; **Not set** selects descriptions without an explicit effort,
   separately from the explicit `none` level. Options come from successful
   descriptions across the database. When several configurations match, a list
   below the filters selects the actual variant; a single match is selected
   automatically. This lets you compare one specific prompt against several
   others. Matching fields line up and scroll together; click the shared
   thumbnail to enlarge it. **Previous meme / Next meme** browse the search
   results, filtered list or duplicate group used to open comparison. Parameter
   filters keep only memes with at least one matching successful description
   on each side. Broadening filters restores hidden memes in their original
   order; an empty result keeps the controls available. Without
   an existing selection, comparison starts with the collection. Missing
   variants show a message instead of another description. Switching views
   preserves comparison filters, variants, meme and scroll until the app closes.
   **Describe and embed this meme** appears beside a missing variant. It describes
   only that meme with the exact selected model, prompt and effort, using the
   configured description backend. The saved description appears immediately,
   before embedding finishes. Navigation remains available during processing.
   While a task is running, **Add to queue** schedules another missing
   variant. Tasks run in click order, one at a time, each with its own captured
   model, prompt, effort and backend/embedding settings. Later changes to filters
   or selections do not alter queued tasks. The header shows the waiting count;
   a queued variant shows its position. The same meme hash and variant can only
   be queued once, including across identical copies. Tasks continue after
   switching views; a failed task leaves a message and the next task starts.
   The queue is kept for the current GUI session.
   The embedding uses `[embed]` and updates this meme's shared search index from
   that exact description, replacing any existing vector and FTS entry together.
   An embedding failure shows a small message, preserves the saved description
   and previous indexes, and is not retried.
   **Back** or Esc restores the original view; Esc first closes an enlarged image.
   **Copy comparison** copies a JSON object with `meme`, `left`, and `right`:
   the relative image path, SHA-256 and dimensions, plus each selected variant's
   model, prompt version, reasoning effort and complete description. Empty fields
   and lists are preserved. The button requires two available descriptions.
   **Copy all pairs** copies `{"comparisons": [...]}` for the current list,
   in its displayed order, using exactly the two variants selected below the
   parameter filters. Memes missing either selected variant or whose files have
   changed or become unavailable are skipped; the status shows copied and
   skipped counts. Export preserves the current preview and selections.
5. **Duplicates.** Use **Duplicate group** for visually similar images or
   **Identical copies** for files with identical contents. Selecting a path
   previews that physical file; copying and opening then use that copy.
   **Back to result** returns to the result, and Esc closes the duplicate list.
6. **Embed described** in List fills missing search indexes in the background
   for the whole collection, regardless of filters or checked files. It uses
   each representative's newest successful description across all models,
   prompts and effort levels, embedded by every configured embedding model.
   Already-indexed descriptions are skipped. Progress and failures
   are shown; clicking again retries missing embeddings.
7. **Deleting files.** Select checkboxes in List and use **Delete selected
   files**, or right-click a file for **Delete file** / **Delete the rest of the group**.
   The latter keeps the clicked file. Deletion is permanent and requires
   confirmation. The application checks file contents immediately before
   deleting; replaced files and filesystem failures are reported. Removing one
   identical copy preserves shared descriptions while another copy remains.
   Deletion is blocked during background describing or embedding.

Scanning and batch describing are run from the CLI. Restart the GUI after a CLI scan
or indexing run to reload collection data. Background embedding from the GUI
refreshes its table and search results automatically. Browsing List and previews
works without Ollama; semantic search and embedding need it running.

## Using memy as a library

Other projects can depend on memy (for example as an editable path dependency)
without the `gui` extra. The stable API is:

```python
from memy.common import connect, load_config
from memy.search import search

cfg = load_config("/abs/path/to/config.toml")
con = connect(cfg["db_path"])
paths = search(con, cfg["embed"], "widening the belt", 10)
```

`memy.search.search_with_hashes(...)` returns `(hash, path)` pairs instead.

## Updating and troubleshooting the collection

| Task | Command or setting |
|---|---|
| Discover files without calling models | `uv run memy scan` |
| Run scan, describe and embed in order | `uv run memy all` |
| Generate missing descriptions and print them | `uv run memy describe -v` |
| Retry recorded description failures | `uv run memy describe --retry-failed` |
| Describe only memes with no successful description under any settings | `uv run memy describe --undescribed-only` |
| Generate missing embeddings from saved descriptions | `uv run memy embed` |
| Retry descriptions and continue through embedding | `uv run memy all --retry-failed` |
| Recompute similarity groups from stored hashes | Change `phash_threshold`, then run `uv run memy scan --regroup-only` |
| Remove stale paths under `image_dir` | `uv run memy scan` |
| Also check stored paths outside `image_dir` | `uv run memy scan --prune-missing` |

`describe --undescribed-only` still needs `--retry-failed` for a failed attempt
under the active settings. `describe`, `embed`, and `all` accept `--limit N`; it
limits the description and embedding work in that run, not the scanned collection.

Descriptions are stored separately by model, `prompt_version` and
`effort_level`. Changing those settings normally adds another variant while
preserving earlier descriptions. `prompt_version` selects a file in `src/memy/prompts/`.
`describe --any-effort` skips memes already described by the same model and
prompt at any effort level. `--shuffle` randomizes eligible descriptions before
applying `--limit`, so each run can start with a different sample. With
`--undescribed-first`, it randomizes within each priority group, keeping memes
without any successful description first. It also shuffles explicit `--path`
files, whose existing limit and replacement behavior stays unchanged. The flag
works with `describe`, `all`, and combined stages such as `describe embed`.
`describe --path FILE...` explicitly re-describes
chosen scanned files and replaces their description for the active settings;
it bypasses normal queue and duplicate skipping and cannot be combined with
`--undescribed-only`.

A meme can hold several indexed descriptions, each embedded by several models;
variants never overwrite each other. CLI `embed` indexes, per meme, the
description matching `[describe]`, falling back to the same model and prompt at
another effort, then the same prompt, then any description (newest first).
`--all-variants` indexes every successful description, `--model` changes whose
descriptions are preferred. The GUI's **Embed described** uses the newest
successful description across all configurations, and the comparison view's
**Describe and embed this meme** adds the generated variant next to existing ones.

Embedding models are `[embed]` plus any `[[embed.extra]]` tables (see
`config.example.toml`); every embed run fills vectors for all of them, or only
those given with `--embed-model NAME`.

Search uses `[embed]`'s model and picks one description per meme for the
`[describe]` variant with the same fallback. For comparisons:

```sh
uv run memy search --embed-model poldense-400M:F16 "query"       # other embedding model
uv run memy search --desc-model gpt-6-astra --prompt vcodex3 --effort high --exact "query"
uv run memy search --all-variants "query"   # every description; best one per meme
```

Databases from before multiple embeddings lose their old single-vector index on
first open; run `embed` once to rebuild it from the saved descriptions.

Individual unreadable images, invalid descriptions and timeouts are recorded as
description failures; use `--retry-failed` after resolving the cause. Codex and
OpenCode process, authentication or quota errors stop the run without recording
a description for the current image, so a normal rerun resumes it. Claude's
recognized usage-limit errors wait and retry automatically. Some free OpenCode
gateways can reject the adapter's restricted tool setup even when the model
works in a normal client session.

If a similar image seems missing from search, check its duplicate group in List.
Groups can contain false positives; lower `phash_threshold` and regroup to make
matching stricter. Scanning and grouping do not delete image files.

For development details and architecture notes, see [AGENTS.md](AGENTS.md) and
the [manual verification guide](TESTING.md). Architecture notes include historical
assumptions; use the current configuration and code for exact behavior.
