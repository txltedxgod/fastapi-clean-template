# fastapi-clean-template

[English](README.md) · [Українська](README.uk.md)

Структурований стартовий сервіс **FastAPI** (`src/main.py`) з CRUD для користувачів у пам’яті, middleware для correlation-ID та заголовками часу обробки запитів.

---

## Архітектура та ендпоїнти

- **Точка входу (`src/main.py`)**: Застосунок FastAPI з маршрутами `/health` і `/api/v1/users` (`GET`, `POST`, `GET /{id}`, `DELETE /{id}`) поверх in-memory сховища (`src/services/service.py`).
- **Додатковий приклад (`app/api/router.py`)**: Альтернативна реалізація, покрита тестами `tests/test_service.py`.

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn src.main:app --reload --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up -d --build
```

## Тестування та лінтинг

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
