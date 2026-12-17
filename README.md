# fastapi-clean-template

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/fastapi-clean-template/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/fastapi-clean-template/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Structured **FastAPI** starter service (`src/main.py`) with in-memory user CRUD, correlation-ID middleware, and request timing headers.

## Highlights

- **Focused Python codebase** — structured around `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Automated verification** — includes local checks and GitHub Actions CI.
- **HTTP API** — exposes `6` documented route(s) including `POST /api/v1/users`.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
CONTRIBUTING.md
Dockerfile
Makefile
SECURITY.md
app/ (__init__.py, api, core, domain...)
docker-compose.yml
pyproject.toml
requirements.txt
src/ (__init__.py, api, core, main.py...)
tests/ (__init__.py, conftest.py, test_api.py, test_service.py)
```

## Quick start

```bash
pip install -r requirements.txt
uvicorn src.main:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## API endpoints

- `POST /api/v1/users`
- `GET /api/v1/users/{user_id}`
- `GET /api/v1/users`
- `GET /health`
- `GET /{user_id}`
- `DELETE /{user_id}`

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
