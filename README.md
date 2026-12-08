# ticket_scanner

An HTTP service that turns the photo of a Spanish shopping receipt into structured JSON: merchant, date, item lines and total, with amounts in cents. Any backend or automated process can use it as an independent piece: send a photo, get back data ready to store.

![Architecture](docs/architecture.svg)

## What it does

- **Reads receipts from photos.** JPEG, PNG, WEBP and HEIC/HEIF (iPhone photos); a long receipt can be split into up to 5 overlapping photos.
- **Returns data ready to store.** A fixed JSON shape with amounts in whole cents, so there are no rounding errors.
- **Checks its own work.** The receipt's arithmetic and date are validated; a doubtful reading comes back as `revisar` with a list of warnings, and unreadable amounts are left empty instead of being invented.
- **Fixes doubtful readings.** When a reading has warnings, a stronger model tries again and the better result is kept.
- **Can run without Google.** An optional local model through Ollama takes over when Google does not answer, or can be the main model.

It has been tested mostly on supermarket receipts (Mercadona, Lidl, Aldi, Carrefour, Dia...), though it works for any shopping receipt (restaurants, shops...).

## How it works

1. **Preprocessing.** The photo is straightened from its EXIF data, scaled down to 2048 px on its longer side, converted to JPEG and stripped of metadata (location included).
2. **Extraction.** A vision model reads the receipt and fills a fixed schema. By default it is Gemini 3.5 Flash-Lite (fast, and free within Google AI Studio's quota). The service talks to models through [Pydantic AI](https://ai.pydantic.dev), so changing provider means changing a variable.
3. **Validation.** Models can be wrong or make things up, so the service checks the receipt's own arithmetic: the lines must add up to the total, and quantity × price must give each line's amount (with a 1-cent margin). It also checks that the date is valid and not in the future, and records whether the model saw a blurred photo or several receipts.
4. **Retry.** If there is any warning, the extraction is repeated with a stronger model (Gemini 3.8 Flash) and the result with fewer warnings is returned. If that second model fails or is slow, the first result is returned.
5. **Fallback (optional).** If Google does not answer or the quota runs out, it can switch to a local model with Ollama.

Each call to a model has a limit of 60 s with Gemini and 180 s with Ollama (the first load of a local model is slow), so that a request never hangs.

## Tech stack

| Layer | Technology | Why |
| --- | --- | --- |
| API | Python, FastAPI | One endpoint for extraction and one for health |
| Models | Gemini through Pydantic AI; Ollama as a local option | Changing provider is changing a variable |
| Images | Pillow with HEIF support | Accepts iPhone photos and removes their metadata |
| Debug log | SQLite in the `data` volume | One row per request, to see why a reading went wrong |
| Containers | Podman with `podman compose`; Ollama with NVIDIA's container toolkit | The local model needs the GPU |
| Tools | `uv`, pytest | Tests run offline with a simulated model |

## Status

| Piece | Status |
| --- | --- |
| Extraction, validation and retry with Gemini | Done |
| Several photos per receipt | Done |
| Local fallback with Ollama (`gemma4:e4b` recommended) | Done |
| Debug log | Done |

## Getting started

Requires Podman with `podman compose` and a free key from [Google AI Studio](https://aistudio.google.com/apikey).

```bash
cp .env.example .env
# edit .env: at least API_KEY and AISTUDIO_KEY
podman compose up -d --build
curl -s 127.0.0.1:8000/health
# {"status":"ok","model":"google:gemini-3.5-flash-lite"}
```

On WSL use `127.0.0.1` instead of `localhost`. Then send a receipt:

```bash
curl -H "X-API-Key: $API_KEY" -F image=@ticket.jpg 127.0.0.1:8000/v1/tickets/extract
```

### Environment variables (`.env`)

| Variable | Default | What it is for |
|---|---|---|
| `API_KEY` | (required) | The password of **your** service: clients send it in the `X-API-Key` header. Make one up, for example with `openssl rand -hex 24`. |
| `AISTUDIO_KEY` | — | Google AI Studio key. The service uses it to call Gemini. **It is not the same as `API_KEY`.** |
| `TICKET_MODEL` | `google:gemini-3.5-flash-lite` | Main model. |
| `TICKET_RETRY_MODEL` | `google:gemini-3.8-flash` | Model for the retry when there are warnings. Empty turns it off. |
| `TICKET_FALLBACK_MODEL` | (empty) | Fallback model if the provider fails, for example `ollama:gemma4:e4b`. |
| `OLLAMA_BASE_URL` | `http://ollama:11434/v1` | Address of Ollama. |
| `IMAGE_MAX_SIDE` | `2048` | Longer side, in px, each photo is scaled down to. |
| `MAX_UPLOAD_MB` | `10` | Maximum size of each photo. |
| `DEBUG_DB_PATH` | `/data/debug.db` | SQLite file with the log of every request. |
| `DEBUG_SAVE_IMAGES` | `false` | If `true`, stores the processed photos in `DEBUG_IMAGES_DIR`. |
| `DEBUG_IMAGES_DIR` | `/data/images` | Folder for those photos. |

Models are written as `provider:name`. The supported providers are `google` and `ollama`.

## Repository layout

| Path | Content |
| --- | --- |
| `ticket_scanner/` | The service: endpoints, image handling, extraction, prompt, schema, validation, debug log and settings |
| `tests/` | Tests with a simulated model, plus one live test against Gemini |
| `scripts/bench_models.py` | Compares local models on your own photos |
| `compose.yaml`, `Containerfile` | The API container and the optional Ollama container |

## Documentation

| Document | Content |
| --- | --- |
| [API](docs/api.md) | Requests, the response, warnings, errors and how to get good results |
| [Ollama](docs/ollama.md) | Setting up the local model, and a comparison of local models on real receipts |
| [Development](docs/development.md) | Tests, the debug log and the code layout |

<!-- readme-verified: 2026-12-08 @ 04297ca -->
