# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**MiroFish** is a multi-agent swarm intelligence / prediction engine. It extracts seed information from user-uploaded documents (PDF/MD/TXT), constructs a knowledge graph, generates agent personas, runs a parallel Twitter + Reddit social simulation, and produces a prediction report with interactive chat.

The system orchestrates three external services: an **OpenAI-compatible LLM** (e.g. Alibaba Qwen via DashScope), **Zep Cloud** (for the knowledge graph + long-term agent memory), and the **OASIS** social-media simulator (`camel-oasis` / `camel-ai`).

## Repository Layout

This is a monorepo with a **Vue 3 frontend**, a **Flask backend**, and shared i18n resources.

```
backend/    Flask API + simulation orchestration (Python ≥3.11, <3.13)
frontend/   Vite + Vue 3 SPA (Node ≥18)
locales/    Shared en.json / zh.json translation files, consumed by both sides
static/     Images used only by README (logos, screenshots)
```

`locales/` is intentionally at the repo root. The backend loads it via `backend/app/utils/locale.py` (path `../../../locales`) and the frontend maps it via the Vite alias `@locales` (`frontend/vite.config.js`). When adding translation keys, update both `en.json` and `zh.json` — the `t()` helper falls back to `zh` silently, so missing keys do not raise.

## Common Commands

Everything is driven from the repo root `package.json`:

```bash
# First-time setup: npm deps (root + frontend) + Python deps via uv
npm run setup:all

# Run frontend (port 3000) + backend (port 5001) together via concurrently
npm run dev

# Run one side only
npm run backend    # cd backend && uv run python run.py
npm run frontend   # cd frontend && npm run dev (vite --host)

# Production frontend build
npm run build      # → frontend/dist via vite build
```

Backend dependency management uses **uv** (see `backend/uv.lock`, `backend/pyproject.toml`). Do not use `pip install` directly — use `uv sync` / `uv add` from inside `backend/` so the lockfile stays in sync. `backend/requirements.txt` exists for reference but uv is the source of truth.

There is no linter or test runner wired up as an npm script. `pytest` + `pytest-asyncio` are declared as optional/dev dependencies in `pyproject.toml`; run them with `cd backend && uv run pytest` when tests exist. No frontend test harness is configured.

## Environment Configuration

All configuration lives in a single `.env` at the **repo root** (copy from `.env.example`). `backend/app/config.py` loads it via a relative path from `backend/app/config.py` (`../../.env`), so running the backend from anywhere other than the provided scripts may fail to find it.

Required keys: `LLM_API_KEY`, `LLM_BASE_URL`, `LLM_MODEL_NAME`, `ZEP_API_KEY`. The backend refuses to start if `LLM_API_KEY` or `ZEP_API_KEY` is missing (see `Config.validate()` in `run.py`). Optional `LLM_BOOST_*` keys enable a faster secondary model — the `.env.example` warns to **omit these lines entirely** if unused rather than leaving them blank.

## Backend Architecture

Entry point is `backend/run.py` → `app.create_app()` (Flask application factory in `backend/app/__init__.py`). It registers three blueprints:

| Prefix              | Blueprint file                   | Responsibility                                                |
|---------------------|----------------------------------|---------------------------------------------------------------|
| `/api/graph`        | `app/api/graph.py`               | Upload docs, generate ontology, build Zep graph               |
| `/api/simulation`   | `app/api/simulation.py`          | Read entities, generate profiles, run OASIS, interview agents |
| `/api/report`       | `app/api/report.py`              | Generate prediction report, chat with report agent            |

Plus `GET /health`. CORS is open for `/api/*`. JSON is configured with `ensure_ascii=False` so Chinese strings render literally.

### The 5-step workflow (frontend steps map to backend services)

1. **Graph build** — `OntologyGenerator` (LLM infers entity/edge types from uploaded docs) → `TextProcessor.split_text` → `GraphBuilderService` ingests chunks into a **Zep graph**.
2. **Environment setup** — `ZepEntityReader` pulls entities that match the defined ontology; `OasisProfileGenerator` turns them into OASIS agent profiles; `SimulationConfigGenerator` uses the LLM to pick `max_rounds`, activity levels, events, etc.
3. **Simulation** — `SimulationManager` prepares a `backend/uploads/simulations/<sim_id>/` directory (profiles + config + state), then `SimulationRunner` spawns **`backend/scripts/run_parallel_simulation.py`** as a **subprocess**, which drives Twitter + Reddit platforms in parallel using `camel-oasis`.
4. **Report generation** — `ReportAgent` (`app/services/report_agent.py`) runs a ReACT loop over `ZepToolsService` (InsightForge, Panorama, QuickSearch, Interview) to produce a sectioned report.
5. **Interaction** — Chat with the report agent or interview individual simulation agents via IPC.

### Long-running jobs & state

There is **no database**. All state is JSON on disk under `backend/uploads/`:

- `uploads/projects/<project_id>/` — original files, `extracted_text.txt`, `project.json`
- `uploads/simulations/<sim_id>/` — `state.json`, `simulation_config.json`, `reddit_profiles.json`, `twitter_profiles.csv`, `twitter/actions.jsonl`, `reddit/actions.jsonl`, `commands/`, `responses/`
- `uploads/reports/<report_id>/` — generated report + `agent_log.jsonl`

`Project` / `ProjectManager` (`app/models/project.py`) and `SimulationManager` own the on-disk layout; always go through them rather than writing files directly. `TaskManager` (`app/models/task.py`) is an **in-memory singleton** tracking background task progress (ephemeral — lost on restart).

Long-running operations (graph build, report generation) are launched with `threading.Thread(..., daemon=True)` inside the Flask process and report progress via `TaskManager.update_task(task_id, progress=..., message=...)`. Clients poll `GET /api/<resource>/task/<task_id>`.

### Simulation subprocess + IPC

The simulation is **not** an in-process task. `SimulationRunner` launches `backend/scripts/run_parallel_simulation.py` via `subprocess` (Windows vs POSIX signal handling differs — see `IS_WINDOWS` in `simulation_runner.py`). `SimulationRunner.register_cleanup()` is called in `create_app` so the parent kills child processes on shutdown.

Runtime communication with the running simulation uses **file-based IPC** (`app/services/simulation_ipc.py`): Flask writes JSON commands to `<sim_dir>/commands/` and polls `<sim_dir>/responses/`. Command types: `INTERVIEW`, `BATCH_INTERVIEW`, `CLOSE_ENV`. When adding a new command type, update both sides (`CommandType` enum and the handler loop in `run_parallel_simulation.py`).

Per-round agent actions are appended to `<sim_dir>/<platform>/actions.jsonl` by the subprocess; the API reads that file to stream progress back to the UI.

### Locale propagation to background threads

`app/utils/locale.py` stores the active locale in `threading.local()`. When you spawn a background thread from a request handler, capture the current locale **before** the thread starts and re-set it inside:

```python
current_locale = get_locale()
def worker():
    set_locale(current_locale)
    ...
```

Every background task in `graph.py` / `simulation.py` / `report.py` follows this pattern — preserve it or translated messages in progress updates will fall back to `zh`.

### LLM calls

All LLM access goes through `app/utils/llm_client.py` (`LLMClient`), which is a thin OpenAI-SDK wrapper pinned to `Config.LLM_*`. Do not instantiate `openai.OpenAI` directly elsewhere — this wrapper is also where boost-model logic is added.

## Frontend Architecture

Vue 3 with the Composition API, Vue Router (history mode), and `vue-i18n@11` in non-legacy mode. No Pinia/Vuex — shared state is kept in the small `src/store/pendingUpload.js` module (a reactive object) and in route params.

Routes (`src/router/index.js`) mirror the 5-step pipeline:

```
/                            → Home.vue
/process/:projectId          → MainView.vue   (steps 1–2: graph build + env setup)
/simulation/:simulationId    → SimulationView.vue
/simulation/:simulationId/start → SimulationRunView.vue
/report/:reportId            → ReportView.vue
/interaction/:reportId       → InteractionView.vue
```

The `Step1GraphBuild` … `Step5Interaction` components in `src/components/` are rendered inside `MainView.vue` based on `currentStep`. `GraphPanel.vue` is the D3 knowledge-graph visualizer shared across steps.

API calls go through `src/api/index.js` — a single axios instance with a 5-minute timeout (ontology generation is slow), an `Accept-Language` request interceptor tied to the current i18n locale, and a `requestWithRetry` helper with exponential backoff. Prefer calling `requestWithRetry(() => service({...}))` for idempotent reads rather than bare `service(...)`.

Vite dev server proxies `/api` → `http://localhost:5001` (`frontend/vite.config.js`), so frontend code should use relative `/api/...` paths in dev; `VITE_API_BASE_URL` overrides the axios baseURL in production.

## Conventions Specific to This Repo

- **Chinese is first-class.** Docstrings, commit messages, log output, and API error messages are primarily Chinese. Keep new user-facing strings in `locales/{en,zh}.json` and access via `t('namespace.key')` — do not hard-code either language in handlers.
- **Windows UTF-8 shim.** `backend/run.py` and `backend/scripts/run_parallel_simulation.py` reconfigure stdout/stderr to UTF-8 **before any other import** to fix OASIS + Windows console encoding. Keep this block at the very top when editing those entry points.
- **`force=true` pattern.** Destructive re-runs (rebuild graph, regenerate report) are gated behind an explicit `force: true` in the POST body and reset project/simulation state before restarting. Follow this pattern for any new re-runnable operation.
- **OASIS action lists** are hard-coded in `Config.OASIS_TWITTER_ACTIONS` / `OASIS_REDDIT_ACTIONS`. These must match the constants the `camel-oasis` version in use supports — update both the config and the `run_*_simulation.py` scripts together if bumping `camel-oasis`.
- **Do not push to `backend/uploads/`** — it is gitignored and contains per-user project data. Mounted as a Docker volume in `docker-compose.yml`.

## Docker

`Dockerfile` is a single-stage Python 3.11 image with Node installed on top; it runs `npm run dev` (frontend + backend concurrently) and exposes `3000` and `5001`. `docker-compose.yml` pulls `ghcr.io/666ghj/mirofish:latest`, reads `.env` from the repo root, and mounts `./backend/uploads` for persistence. The image is built and pushed by `.github/workflows/docker-image.yml` on tag pushes.
