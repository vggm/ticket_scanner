# Ollama (local fallback model)

Ollama runs in its own container with access to the NVIDIA GPU (CDI). The *NVIDIA Container Toolkit* has to be installed once and the GPU description generated (on Arch: `sudo pacman -S nvidia-container-toolkit`; on other distributions, NVIDIA's package):

```bash
sudo nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml
podman run --rm --device nvidia.com/gpu=all docker.io/library/ubuntu:24.04 nvidia-smi -L   # must list the GPU
```

On WSL it works the same: `nvidia-ctk` detects WSL mode. Then:

```bash
podman compose --profile ollama up -d
podman compose exec ollama ollama pull gemma4:e4b
```

Then set `TICKET_FALLBACK_MODEL=ollama:gemma4:e4b` in `.env` (with `OLLAMA_BASE_URL` at its default) and add `COMPOSE_PROFILES=ollama`, so that `podman compose up -d` also starts Ollama without having to pass `--profile ollama`. Restart with `podman compose up -d`. You can also use it as the main model (`TICKET_MODEL=ollama:gemma4:e4b`) to avoid depending on Google.

The first request on a new machine takes about a minute, because the CUDA kernels are compiled for the GPU. They are stored in the `ollama` volume, so later cold loads take about 8 s, even if the container is recreated.

The service asks Ollama's models to answer without reasoning first (*thinking*), which is what takes the most time. Measured with a 12 GB RTX 5070 and 8 supermarket receipts (Mercadona, Aldi, Lidl and Dia), compared with what each receipt says:

| Model | Receipts read correctly | Errors without a warning | VRAM | Warm | Comment |
|---|---|---|---|---|---|
| `gemma4:e4b` | 6/8 | 1 (year of the date) | 5.3 GB | 2–11 s | Recommended: the best at reading discounts and offers. |
| `qwen3.5:4b` | 4/8 | 0 | 4.2 GB | 3–10 s | Lighter. Skips discounts and mistakes Aldi's VAT code for the quantity. |
| `qwen3.5:9b` | 4/8 | 0 | 5.9 GB* | 5–16 s | No better than the 4B one. |
| `qwen3-vl:4b-instruct` | 4/8 | 1 (tax ID) | 4.3 GB* | 3.5–13.5 s | Puts other digits in the tax ID. |
| `glm-ocr` | 5/8 | 2 (tax ID) | 3.8 GB | 1–3 s | Only with its official prompt and a description-and-amount template, which the service does not use. Gives no quantities or prices. |
| `lfm3-vl:2b` | 0/8 | 0 | 2.5 GB | 1.5–5.5 s | Does not fill the fields properly. |
| `qwen3-vl:8b` | — | — | 6.6 GB* | 49 s | Not recommended: it is the variant that always reasons. With `qwen3-vl`, use the `-instruct` tags. |

Gemini 3.5 Flash-Lite read all 8 correctly. The VRAM is what `nvidia-smi` shows with the model loaded; the ones marked with * are what `ollama ps` reports, which under-reports it (for `gemma4:e4b` it says 538 MB).

To compare models with your own photos (with the models already pulled into Ollama; the container publishes port 11434 on `127.0.0.1` only):

```bash
uv run python scripts/bench_models.py --images carpeta_de_fotos gemma4:e4b qwen3.5:4b
```
