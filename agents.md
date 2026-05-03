# AGENTS.md

Context for AI coding assistants (Claude Code, Codex, Cursor, Copilot) working in this repo.

## What this repo is

**Kitchen Copilot** — a tablet-first recipe companion. Primary remote: [github.com/phillipdunn/kitchen-copilot](https://github.com/phillipdunn/kitchen-copilot). The Python backend in `backend/` came from the original challenge and should not be changed unless the user asks. Help build the frontend and Node BFF, not refactor the backend by default.

## Layout

```
.
├── README.md            # How to run the stack
├── backend/             # FastAPI + pydantic-ai. Done. Don't touch unless asked.
│   ├── README.md        # Endpoints, state model, agent tools, env vars
│   ├── src/
│   │   ├── main.py      # FastAPI app: /upload, /copilotkit (AG-UI mount), /health
│   │   ├── agents.py    # pydantic-ai agents + tools (scale, substitute, progress)
│   │   └── models.py    # Pydantic types (Recipe, RecipeContext, ...)
│   └── tests/
├── runtime/             # Node CopilotRuntime BFF → Python /copilotkit
├── frontend/            # Vite + React + CopilotKit
├── docker-compose.yml
└── data/                # Sample recipes
```

## Stack

- **Backend:** Python 3.11+, `uv`, FastAPI, pydantic-ai, AG-UI protocol. Runs on port 8000.
- **BFF:** Node, Express, `@copilotkit/runtime`. Runs on port 3001.
- **Frontend:** Vite + React + CopilotKit. Proxies `/copilotkit` to the BFF in dev.

## Commands

Backend (run from `backend/`):

```bash
uv sync --extra test
uv run uvicorn src.main:app --reload --port 8000
make test # all tests
make test-unit # fast, no API calls
make test-integration # hits real LLM, needs a key
make lint # ruff check
make format # ruff format
```

BFF (run from `runtime/`):

```bash
npm install
npm run dev
```

Full stack: `docker-compose up backend` plus `runtime` and `frontend` as above.

## Backend contract (what the frontend needs)

- `POST /upload` — returns `{ threadId, state: RecipeContext, ... }`. State goes into `useCoAgent`.
- `POST /copilotkit` — AG-UI endpoint. The BFF's `HttpAgent` targets this; the browser talks to the BFF only.
- State shape in `backend/src/models.py` — `RecipeContext` is the source of truth.
- Agent name: `recipe_agent`. Tools: `scale_recipe`, `substitute_ingredient`, `update_cooking_progress`.

See `backend/README.md` for examples and payload shapes. OpenAPI at `http://localhost:8000/docs` when the server is running.

## Conventions

- **Python:** ruff for lint and format. British English in comments and docs where it matters. No new files unless needed. Prefer editing existing files.
- **Env:** `LLM_MODEL` prefix picks the provider — `gpt-*`, `o1`, `o3`, `o4` → OpenAI; `gemini-*` → Google. Adding a new provider means extending `build_model()` in `backend/src/agents.py`.
- **State mutation:** The agent changes state through tool calls that return `StateSnapshotEvent`. The frontend reacts to state, it should not parse chat content.
- **Commits:** Small, real messages. Git history is part of the story.

## Gotchas

- `starlette` is pinned `<1.0` in `backend/pyproject.toml`. Starlette 1.0 dropped `on_startup`/`on_shutdown`, which pydantic-ai's AG-UI app still uses. Don't remove the pin unless pydantic-ai has fixed it.
- `load_dotenv()` looks at the current working directory. The repo's `.env` lives at the root for Docker; the backend process expects one inside `backend/` when run directly.
- `.env` values must **not** be quoted. python-dotenv strips quotes, `docker-compose`'s `env_file` does not. `LLM_MODEL="gpt-4o"` works locally, breaks in Docker.
- Integration tests hit real LLM APIs. They cost money on OpenAI and burn Gemini free-tier quota. Don't run them in a loop.
- The backend hardcodes model selection via `build_model()`. Don't reintroduce `GoogleModel(MODEL_NAME)` directly — it breaks OpenAI configurations.

## Out of scope

- Do not refactor the backend unless asked.
- Do not upgrade dependencies unless asked. Upgrades have already broken `starlette` once.
- Do not add feature flags, abstractions, or "future-proofing" layers unless the user asks.

## Style

- Direct, short sentences. British spelling.
- No emojis unless the user asks.
- No motivational fluff. State the fact, move on.
