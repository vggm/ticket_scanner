# Development

## Debug log

Every request is stored in the `extractions` table of `/data/debug.db` (in the `data` volume). It stores:
- the hash of the photos;
- the model used, and whether there was a retry or a fallback;
- the warnings, the tokens used and the latency;
- the model's raw extraction and the response.

```bash
podman compose exec api python -c "import sqlite3; [print(r) for r in sqlite3.connect('/data/debug.db').execute('select created_at, http_status, status, model_used, latency_ms, warnings from extractions order by id desc limit 10')]"
```

## Tests

```bash
uv sync
uv run pytest                                              # offline tests (simulated model)
LIVE_TICKET_IMAGE=ticket.jpg uv run pytest -m live -s      # real test against Gemini (needs AISTUDIO_KEY)
```

## Code layout

```
ticket_scanner/
  api.py          endpoints, authentication, HTTP errors and logging
  image.py        validation and preprocessing of photos
  extractor.py    model call, retry and fallback (Pydantic AI)
  prompt.py       instructions for the model
  schema.py       extraction and response schema (cents)
  validation.py   arithmetic and consistency checks
  debug_log.py    logging to SQLite
  config.py       environment variables
```
