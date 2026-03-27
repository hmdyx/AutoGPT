## Cursor Cloud specific instructions

### Project Overview
AutoGPT monorepo with three Python subprojects (all using Poetry, Python 3.10):
- `benchmark/` — agbenchmark, the shared benchmarking framework
- `autogpts/forge/` — Forge agent template/SDK (FastAPI on port 8000)
- `autogpts/autogpt/` — Main AutoGPT agent

### System Dependencies
- Python 3.10 (from deadsnakes PPA; the lock files are incompatible with Python 3.12)
- `python3.10-dev` and `build-essential` for C extensions (multidict, frozenlist, aiohttp)
- Poetry must be on PATH: `export PATH="/home/ubuntu/.local/bin:$PATH"`

### Dependency Install Order
The benchmark package is a local dependency of both Forge and AutoGPT. Install in this order:
1. `cd benchmark && poetry install`
2. `cd autogpts/forge && poetry install --no-root` (no root because package name doesn't match directory layout)
3. `cd autogpts/autogpt && poetry install`

### Running Services
- **Forge agent**: `cd autogpts/forge && poetry run python -m forge` (serves on port 8000)
  - Requires `.env` file — copy from `.env.example` if it doesn't exist
  - Agent Protocol API base: `http://localhost:8000/ap/v1/agent/tasks`
- **AutoGPT agent**: requires `OPENAI_API_KEY` in `.env`; see `autogpts/autogpt/README.md`

### Linting
- `poetry run black --check <src>/` — code formatting
- `poetry run isort --check-only <src>/` — import sorting
- `poetry run flake8 <src>/ --max-line-length 88 --extend-ignore=E203,W503` — style checks

### Testing
- AutoGPT unit tests: `cd autogpts/autogpt && poetry run pytest tests/unit/ -q`
  - Some tests require `OPENAI_API_KEY`; skip with `-k "not test_command_call"`
- Forge has no test suite

### Gotchas
- Poetry 2.x requires `--no-root` for Forge install since it has no `packages` config
- The `port` variable in `forge/__main__.py` is read from env as string; works fine with uvicorn
- Pre-existing lint failures exist in Forge (black/isort/flake8) — these are upstream issues
