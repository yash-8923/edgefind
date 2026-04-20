
# file-search

> Search your files by **meaning**, not by filename or keyword.

Forget what you named a file? Remember only what it was *about*? This tool finds it. Type a vague description — it returns the most relevant files from your machine, ranked by semantic similarity.

**No internet. No AI API. No GPU needed. Runs fully local on CPU.**

---

## What It Does

You index a folder once. Then you search it in plain English.

```
$ uv run python main.py search "how to connect to postgres"
[1] Score: 0.81   db_config.py       → C:\Projects\app\db_config.py
[2] Score: 0.74   notes.md           → C:\Projects\docs\notes.md
```

It finds files even if they never contain the exact words you typed.

---

## How It Works (Internal)

### Stack
| Component | Tool | Purpose |
|---|---|---|
| Embedding model | `all-MiniLM-L6-v2` (22M params) | Converts text → 384-dim vectors |
| Vector database | `Qdrant` (local, on-disk) | Stores + searches vectors |
| File parsing | `pdfminer.six`, `python-docx` | Extracts text from PDF/DOCX |
| Resource monitor | `psutil` | Shows RAM + CPU at each step |
| Package manager | `uv` | Fast dependency management |

### Indexing Pipeline
```
Directory scan
    → skip unchanged files (SHA-256 hash check)
    → extract text (plain / docx / pdf)
    → [optional] redact sensitive lines (passwords, tokens, keys)
    → chunk text into ~200-word pieces
    → embed each chunk → 384-dim float vector
    → upsert vectors + metadata into Qdrant (on-disk, saves RAM)
    → save file hash to cache (indexed_files.json)
```

### Search Pipeline
```
User query string
    → embed query → 384-dim vector
    → cosine similarity search in Qdrant (fetches top_k × 5 candidates)
    → deduplicate: keep best-scoring chunk per unique file
    → filter: drop results below score threshold (0.35)
    → return top N unique files with clickable path + content preview
```

### Key Design Choices

**Chunking** — Files split into ~200-word chunks before embedding. MiniLM max input is 256 tokens; chunking ensures no text is silently truncated and improves recall for long files.

**Deduplication** — Each chunk becomes a separate vector point. Without dedup, one file with 10 matching chunks would flood results. Search fetches `top_k × 5` raw results, groups by filepath, keeps highest score, then re-ranks.

**Score threshold** — Cosine similarity below `0.35` means the file is not meaningfully related. These are filtered out instead of padding results with noise. Tunable via `SCORE_THRESHOLD` in `main.py`.

**on_disk=True** — Qdrant vectors stored on disk, not RAM. Slower queries (~10–50ms extra) but keeps memory footprint low on CPU-only machines with 8 GB RAM.

**SHA-256 change detection** — On re-index, unchanged files are skipped instantly. Only new or modified files are re-embedded. Makes repeat indexing fast.

**Redaction** — Optional (`--redact` flag). Lines containing keywords like `password`, `api_key`, `token`, `bearer`, `jwt` etc. are replaced with `[REDACTED]` before embedding. Sensitive data never enters the vector DB.

---

## Supported File Types

| Category | Extensions |
|---|---|
| Code & text | `.py .js .ts .go .rs .java .c .cpp .cs .rb .php .swift .kt .sh .bat .sql` |
| Config & data | `.json .yaml .yml .toml .ini .cfg .env .xml` |
| Docs | `.txt .md .log` |
| Office | `.docx .pdf` |

---

## Setup (First Time)

**Requirements:** Python 3.12+, [`uv`](https://docs.astral.sh/uv/getting-started/installation/)

```bash
cd file-search
uv sync
```

First run downloads the embedding model (~90 MB, cached after that).

---

## Usage

### Index a directory
```bash
uv run python main.py index C:\Users\You\Documents
```

With sensitive data redaction:
```bash
uv run python main.py index C:\Users\You\Documents --redact
```

### Search
```bash
uv run python main.py search "database connection string"
uv run python main.py search "authentication middleware" --top 10
```

### Other commands
```bash
uv run python main.py stats    # indexed file count + live RAM/CPU usage
uv run python main.py clear    # wipe all indexed data and cache
```

---

## Resource Usage (CPU-only, 8 GB RAM machine)

| Phase | RAM | CPU |
|---|---|---|
| Model load (once) | ~90 MB | spike then idle |
| Indexing (per file) | ~200–350 MB total | moderate |
| Search query | ~200 MB | brief spike |
| Idle after search | ~200 MB | ~0% |

---

## Project Structure

```
file-search/
├── main.py              # all logic: index, search, dedup, redact, CLI
├── pyproject.toml       # uv-managed dependencies
├── uv.lock              # locked dep versions
├── indexed_files.json   # hash cache (auto-created on first index)
├── qdrant_db/           # local vector database (auto-created)
└── file_search.log      # error + event log (auto-created)
```

---

## Logs

All errors and events written to `file_search.log`. Nothing printed to console except results and resource stats.

---

## What Was Intentionally Left Out

- ❌ No LLM / GPT / Groq — pure vector search, no answer generation
- ❌ No cloud / remote DB — fully offline
- ❌ No GPU dependency — CPU only
- ❌ No Docker required — runs directly via `uv`
