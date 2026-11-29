# Python CI/CD Kata

Workshop project (fork): a tiny FastAPI service that simulates rolling a die, used to practise
CI/CD. GitHub Actions runs lint, format, type and test checks; on `main` it builds and pushes a
Docker image to Docker Hub and triggers a deploy on Render.

## Stack
- Python 3.13 (`.python-version`), managed with `uv` (`pyproject.toml` + `uv.lock`)
- FastAPI (`fastapi[standard]`), served with uvicorn
- Dev tools: ruff (lint with `select = ["ALL"]` + format, line length 150), pyright (strict), pytest, pre-commit
- Docker; GitHub Actions; Render

## Structure
- `app/main.py` -> `create_app()` registers the routes: `/` redirects to `/dice`, `/dice` (home page), `/dice/roll`
- `app/application/` -> one module per use case (`get_dice_roll.py`, `get_home_page.py`)
- `tests/application/` -> pytest tests mirroring `app/application/`
- `.github/workflows/code-quality.yml` -> CI/CD pipeline
- `.pre-commit-config.yaml` -> ruff check --fix, ruff format, pyright, pytest on commit

## Commands
```bash
uv sync                                                    # install deps (creates .venv)
PYTHONPATH=app uv run uvicorn main:app --port 8000 --reload  # run locally
uv run ruff check .          # lint
uv run ruff format .         # format (CI uses: uv run ruff format --check .)
uv run pyright               # strict type check
uv run pytest                # tests
uv run pre-commit install    # enable hooks
```
Windows (PowerShell) venv activation: `.\.venv\Scripts\Activate.ps1`.
For the run command on PowerShell: `$env:PYTHONPATH="app"; uv run uvicorn main:app --port 8000 --reload`.

## CI/CD
- Every push/PR: lint, format check, pyright, pytest (parallel jobs).
- Push to `main` only: build and push `<DOCKERHUB_USERNAME>/simple-service:{latest,<sha>}`, then call the Render deploy hook.
- Secrets live in GitHub: `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`, `RENDER_DEPLOY_HOOK_URL`. Never commit them.

## Conventions
- New endpoint = new module in `app/application/` + route in `create_app()` + test in `tests/application/`.
- Code must pass ruff `ALL` rules and pyright strict: full type hints, docstrings where ruff requires them.
- Keep `uv.lock` committed and in sync (`uv add` / `uv remove`, never edit by hand).
- Run the same four checks as CI before pushing; the deploy only happens if all pass.

## Workflow
- One branch per change (`feature/`, `refactor/`, `critical/`, `docs/`) from `main`; Conventional Commits.
- Before saying "done": ruff check, ruff format --check, pyright and pytest all pass locally.
