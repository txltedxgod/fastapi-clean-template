# fastapi-clean-template

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/fastapi-clean-template/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/fastapi-clean-template/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Структурований стартовий сервіс **FastAPI** (`src/main.py`) з CRUD для користувачів у пам’яті, middleware для correlation-ID та заголовками часу обробки запитів.

## Ключові особливості

- **Чітка структура на Python** — основні компоненти зосереджені в `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.
- **HTTP API** — надає `6` маршрутів, зокрема `POST /api/v1/users`.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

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

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn src.main:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Ендпоїнти API

- `POST /api/v1/users`
- `GET /api/v1/users/{user_id}`
- `GET /api/v1/users`
- `GET /health`
- `GET /{user_id}`
- `DELETE /{user_id}`

## Тестування

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
