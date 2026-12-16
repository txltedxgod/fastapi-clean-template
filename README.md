# fastapi-clean-template

[English](README.md) · [Українська](README.uk.md)

Structured **FastAPI** starter service (`src/main.py`) with in-memory user CRUD, correlation-ID middleware, and request timing headers.

---

## Architecture & Endpoints

- **Entrypoint (`src/main.py`)**: FastAPI app with `/health` and `/api/v1/users` (`GET`, `POST`, `GET /{id}`, `DELETE /{id}`), backed by an in-memory store (`src/services/service.py`).
- **Legacy sample (`app/api/router.py`)**: Secondary sample implementation covered by `tests/test_service.py`.

## Quick Start

```bash
pip install -r requirements.txt
uvicorn src.main:app --reload --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up -d --build
```

## Testing & Linting

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
