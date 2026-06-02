# ToolHub — a general-purpose MCP server

ToolHub is a **Model Context Protocol (MCP)** server that gives any MCP client —
Claude Desktop, an IDE, or your own agent — a small, reliable developer toolkit.
It's deliberately **domain-neutral**: general infrastructure, not a wrapper around
one product's API.

It exposes four tools, two resources, and a reusable prompt:

| Tool | What it does | Safety |
|------|--------------|--------|
| `read_file`  | Read a UTF-8 text file from the workspace | sandboxed to the workspace dir |
| `write_file` | Write/append a text file (creates parent dirs) | sandboxed; path traversal blocked |
| `run_sql`    | Run one SQL statement against a local SQLite DB | optional read-only mode; `?` params |
| `web_fetch`  | Fetch an http(s) URL and return clean text | markup/script/style stripped, truncated |
| `parse_document` | Extract text from a `.pdf` or `.docx` | sandboxed; type-checked |

Resources: `toolhub://docs/{name}` (bundled docs) and `toolhub://schema` (the live
DB schema). Prompt: `research_and_summarize(url, question)` chains fetch → answer → save.

## Why it's built this way (the parts that matter)

- **Sandboxed file access.** `read_file`/`write_file` resolve every path *inside* a
  configured workspace root and reject anything that escapes it — so `../../etc/passwd`
  is refused. Path traversal is the single most common MCP file-tool vulnerability.
- **Parameterized, optionally read-only SQL.** Values go through `?` placeholders, and
  `TOOLHUB_SQL_READ_ONLY=true` restricts the agent to `SELECT`/`WITH`/`PRAGMA`/`EXPLAIN`.
- **Dependency-light web cleaning.** HTML → text uses only the standard library's
  parser (no bloated scraping stack), strips scripts/styles, and truncates to a budget.
- **Typed everything.** Every tool input is a Pydantic model with constraints and
  descriptions; every tool sets MCP annotations (`readOnlyHint`, `destructiveHint`, …).
- **Thin runtime, testable core.** Business logic lives in `toolhub/tools/*` as plain
  functions; `server.py` only wraps them as MCP tools. The unit tests hit the logic
  directly — no live server needed.

## Quickstart

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # optional — ToolHub runs with defaults out of the box

# Run as a local stdio server (what Claude Desktop / IDEs use)
python -m toolhub.server

# Or as a remote HTTP service with an X-API-Key gate
TOOLHUB_API_KEY=secret python -m toolhub.server --http
```

### Connect from Claude Desktop

Copy `claude_desktop_config.example.json` into your Claude Desktop config
(`claude_desktop_config.json`), set the absolute `cwd`, and restart. ToolHub's
five tools then appear in the client.

### See it work end-to-end

```bash
python client_demo.py
```

This launches the server as a subprocess and runs a real multi-tool workflow through
an MCP client: `run_sql` (find cheap in-stock products) → `web_fetch` (read a page) →
`write_file` (save a report) → `read_file` (verify the round-trip).

## Run in Docker

```bash
docker build -t toolhub .
docker run -p 8000:8000 -e TOOLHUB_API_KEY=secret toolhub
```

## Tests

```bash
pip install -r requirements-dev.txt
ruff check toolhub tests
pytest -q          # file sandbox, SQL, and HTML-cleaning unit tests
```

## Project layout

```
toolhub/
  config.py        typed settings from .env
  errors.py        actionable error helper
  server.py        FastMCP server: 4 tools + 2 resources + 1 prompt + HTTP auth
  tools/
    files.py       sandboxed read_file / write_file
    database.py    run_sql over SQLite (auto-seeded sample DB)
    web.py         web_fetch + stdlib HTML→text cleaner
    documents.py   parse_document (PDF via pypdf, DOCX via python-docx)
client_demo.py     a Python MCP client running the multi-tool workflow
tests/             unit tests for the tool logic
sample_data/       bundled welcome.md + auto-seeded toolhub.db
```

## Resume line (once deployed + on GitHub)

> *ToolHub — a domain-neutral MCP server (FastMCP) exposing sandboxed file ops,
> parameterized SQL, web fetching, and PDF/DOCX parsing as typed tools, with an
> API-key-gated HTTP transport and a Python MCP client demo.*

## What I'd do next

A live hosted demo with a GIF of Claude Desktop calling the tools, OAuth2 as an
alternative to the API key, and a couple more tools (e.g. `list_dir`, `http_post`).
