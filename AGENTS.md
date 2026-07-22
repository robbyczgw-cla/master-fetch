# AGENTS.md

## Cursor Cloud specific instructions

### What this is
Hound (`hound-mcp`, package dir `src/master_fetch`) is a single local Python MCP
server for AI web research (tools: `smart_fetch`, `smart_crawl`, `smart_search`,
`screenshot`, `cache_clear`, `version`). There is no database server, no
docker-compose, and no separate frontend — it is one process spawned on demand
by an MCP client. Optional TypeScript Pi extension lives in `pi-extension/` and
has no build/test of its own.

### Environment
- The update script installs into a project virtualenv at `.venv/` (gitignored).
  Activate it before running anything: `source .venv/bin/activate`. Standard
  install/test commands are in `CONTRIBUTING.md` and `.github/workflows/ci.yml`.
- Python `>=3.11` (VM has 3.12). `python3 -m venv` needs the `python3.12-venv`
  apt package (installed during setup; not part of the update script).
- The `[all]` extra + `playwright install chromium` enable browser/anti-bot/
  screenshot/OCR. Without them, Hound degrades to HTTP-only mode. `playwright
  install chromium` downloads a browser to `~/.cache/ms-playwright` and is NOT in
  the update script (it is not a Python dependency); run it manually if you need
  the browser tier.

### Running / testing
- Run (stdio, default; this is what clients spawn): `hound`
- Run (HTTP transport): `hound --http --host 127.0.0.1 --port 8765` → POST JSON-RPC
  to `http://127.0.0.1:8765/mcp` with header `Accept: application/json, text/event-stream`
  (responses are SSE `text/event-stream`, not plain JSON).
- Health check: `hound --doctor`. Note it flags any other running `hound` process
  as a "stale server" — that is expected if you left an HTTP server running.
- Unit tests: `pytest tests/` (~805 tests, ~30s). `e2e` tests are excluded by
  default via `addopts = -m "not e2e"`; run them with `pytest -m e2e tests/e2e_mcp_test.py`.
  These e2e tests spawn a real `hound` subprocess and make LIVE web requests, so
  they need network egress. As of this writing one e2e test
  (`test_tool_definitions`) fails on a stale string assertion against the current
  tool description — this is a pre-existing test/code drift, not an env problem.
- No linter/formatter is configured (no ruff/black/flake8/mypy, no Makefile). CI
  runs tests only.

### Gotchas
- `pythonpath = ["src"]` in `pyproject.toml` makes pytest import `master_fetch`
  from `src/`, not the installed wheel. Editable install is still recommended so
  the `hound` console script resolves.
- Real `smart_fetch`/`smart_search` require internet egress. Unit tests mock the
  network and do not.
