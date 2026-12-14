# Nothing Up

**Open harness and factory for training, evaluating, and auditing small language models.**

Most language models are made in furnaces nobody can see, from a record nobody has read. Nothing Up is built around the opposite premise: every corpus row carries its source, rights, and hash; every run is a versioned, content-addressed document; and every reading sits in a checkable ledger.

The name is the trick: the conjurer shows empty hands. Nothing is up the sleeve, because the corpus, the spec, and the receipt are shown in daylight.

**Website:** [nothingup.org](https://nothingup.org) · **The Charter:** [nothingup.org/purpose](https://nothingup.org/purpose) · **Licensing:** [nothingup.org/licensing](https://nothingup.org/licensing)

---

## How it fits together

One backend engine (`Nothing-up/engine`) exposes a single `/api/factory/*` HTTP/OpenAPI contract — backed by local SQLite in offline mode or Postgres in cloud mode — so the web, desktop, and terminal clients stay in lockstep.

```text
                   ┌──────────────────────────────────────┐
                   │      Nothing-up/engine (Python)      │
                   │  /api/factory/* (SQLite or Postgres) │
                   │  MLX (Mac) · PyTorch/CUDA (PC/Cloud) │
                   └──────────────────┬───────────────────┘
                                      │ Single HTTP/OpenAPI Contract
          ┌───────────────────────────┼────────────────────────────┐
          ▼                           ▼                            ▼
   Nothing-up/site            Nothing-up/factory           Nothing-up/factory
   nothingup.org              apps/desktop (Tauri v2)      apps/tui (Textual)
   (Astro + factory-ui)       (macOS · Windows · Linux)    (CI parity-checked)
```

---

## Repositories

| Repository | Stack | What it is | Licence |
| --- | --- | --- | --- |
| [**Nothing-up/engine**](https://github.com/Nothing-up/engine) | Python (`nothingup` / `nup`) | MLX & PyTorch pretraining, LoRA/SFT fine-tuning, evaluation, corpus/tokeniser tooling, and the unified `/api/factory/*` FastAPI engine. | Apache-2.0 |
| [**Nothing-up/factory**](https://github.com/Nothing-up/factory) | TypeScript · Rust · Python | Unified client suite: shared React UI (`@nothingup/factory-ui`), macOS/Windows/Linux Tauri v2 desktop app (`@nothingup/factory-desktop`), and Textual/Rich terminal UI (`nothingup-tui`). | Apache-2.0 |
| [**Nothing-up/site**](https://github.com/Nothing-up/site) | Astro · React | The [nothingup.org](https://nothingup.org) website, consuming `@nothingup/factory-ui`, `@nothingup/book`, and `@nothingup/games` directly as packages. | Apache-2.0 (code) · CC BY-NC 4.0 (content) |
| [**Nothing-up/book**](https://github.com/Nothing-up/book) | Markdown · Python (`@nothingup/book`) | The manuscript, footnote sidecars, EPUB builder, cover art, diagrams, and published artifacts for *Nothing Up*. | Apache-2.0 (code) · CC BY-NC 4.0 (text & art) |
| [**Nothing-up/games**](https://github.com/Nothing-up/games) | TypeScript (`@nothingup/games`) | Browser game engine, simulation harness, and cartridges (*Drake's World*, *Sovereign Australia*, *Rock Giant*, *Kraken*, *Harbour*). | Apache-2.0 (code) · CC BY-NC 4.0 (content) |
| [**Nothing-up/liberty-machine**](https://github.com/Nothing-up/liberty-machine) | Astro · React | Internal governance, drones, checkpoints, and VSM console (private). | Private |
| **`site/data/world/`** (inside [`Nothing-up/site`](https://github.com/Nothing-up/site)) | JSON · JSON Schema | Open, citation-enforced global AI datasets — countries, Australian data centres (PUE & TFLOP/s per W), subsea cables, universities, trade agreements, clean energy pipeline, NRF co-investors, and Treasury grounding. | CC BY 4.0 |

> [`Nothing-up/nothing-up-my-sleeve`](https://github.com/Nothing-up/nothing-up-my-sleeve) is archived — its code and history have been split into `engine`, `factory`, `site`, `book`, and `games`.

---

## Quickstart

### 1. Run the engine locally

Requires Python 3.12 and [`uv`](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/Nothing-up/engine.git
cd engine

# Apple Silicon Mac (MLX)
uv sync --group mac

# Or Windows / Linux with NVIDIA CUDA
uv sync --group cuda --group hf

# Inspect local hardware ceiling and run a 20-step Ned Kelly 7M smoke train
uv run nothingup hardware
uv run nothingup smoke --steps 20

# Start the local Factory API server (SQLite mode)
uv run nothingup serve --host 127.0.0.1 --port 8787 --local
```

### 2. Open the Factory (Terminal, Desktop, or Web)

**Terminal UI (SSH-ready, zero browser):**

```bash
uv tool install "nothingup-tui @ git+https://github.com/Nothing-up/factory.git#subdirectory=apps/tui"
nothingup-tui                                # local standalone SQLite mode
nothingup-tui --remote http://gpu-box:8787   # connect to a remote GPU box
```

**Desktop App (macOS, Windows, Linux):**

```bash
uv tool install "nothingup @ git+https://github.com/Nothing-up/engine.git"
git clone https://github.com/Nothing-up/factory.git
cd factory && pnpm install && pnpm dev:desktop
```

**Website (`nothingup.org`):**

```bash
git clone https://github.com/Nothing-up/site.git
cd site && pnpm install && pnpm dev          # http://localhost:4321 (/api -> :8787)
```

---

## Principles

- **Provenance by manifest.** Every training title is tracked with its source, rights, and hash. Every figure in `reach-data` carries its `{ value, unit, kind, source, url, checked }` citation so official statistics are never blurred with estimates.
- **A run is a document.** Every training setting lives in a versioned JSON Schema (`run.schema.json`), and every checkpoint and evaluation is content-addressed by what produced it.
- **One contract, every surface.** Web, desktop, and terminal clients share the same `/api/factory/*` engine contract and run locally on your own hardware without a cloud account.

---

## Licences & Contact

- **Code** (`engine`, `factory`, `site`, `book` build scripts, and `games` engine): **Apache-2.0** — build anything with it, for any purpose.
- **Global AI & Australia datasets** (`reach-data`): **CC BY 4.0** — share and adapt with attribution to Nothing Up and the cited primary sources.
- **Corpus manifests, synthetic lessons, browser weights, book, game content, and site content**: **CC BY-NC 4.0** — free for non-commercial training and research with attribution; commercial release of models trained on the NC corpus requires prior written approval. See [`Nothing-up/site/NOTICE.md`](https://github.com/Nothing-up/site/blob/main/NOTICE.md) and [nothingup.org/licensing](https://nothingup.org/licensing).

Questions, data corrections, or commercial licence requests: open an issue in the relevant repository or write to [hello@nothingup.org](mailto:hello@nothingup.org).
