# Лабораторная работа №8 Личный трекер задач (ToDo)
**Студент:** Метиков Даниил  
**Группа:** 932401

**Цель:** Создать персональный список задач с приоритетами и статусами.


**Стек:** HTML5, CSS3 (Flex/Grid), JS ES6+ (модули, fetch, async/await) · Python 3.10+, FastAPI, Uvicorn · SQLite.

## Возможности

- CRUD задач: создание, просмотр, редактирование, удаление
- Фильтры по статусу и приоритету, сортировка по дате создания (сначала новые / старые)
- Добавление и редактирование в модальном окне (`<dialog>`)
- Индикатор прогресса: «Выполнено N из M» и полоса с `role="progressbar"`
- Быстрая отметка «выполнено» чекбоксом
- Адаптивная вёрстка (mobile-first), семантические теги, aria-атрибуты
- Валидация на клиенте (JS) и на сервере (Pydantic + `CHECK` в БД)
- Единый формат ошибок API (400/404/500) и понятные сообщения в интерфейсе

## Запуск

```powershell
# 1. Создать виртуальное окружение
python -m venv venv

# 2. Установить зависимости
venv\Scripts\python -m pip install -r requirements.txt

# 3. Запустить сервер
venv\Scripts\python -m uvicorn app.main:app --reload --port 8080
```

Откройте в браузере:
- приложение — http://127.0.0.1:8080

Остановить сервер — `Ctrl + C` в терминале.

Файл БД `todo.db` создаётся автоматически в корне проекта при первом запуске.



## Схема БД

Одна таблица `tasks`:

| Поле          | Тип      | Ограничения                                              |
|---------------|----------|----------------------------------------------------------|
| `id`          | INTEGER  | PRIMARY KEY                                              |
| `title`       | TEXT     | NOT NULL (на сервере — не пустое, до 200 символов)       |
| `description` | TEXT     | может быть NULL (до 2000 символов)                       |
| `priority`    | TEXT     | `CHECK(priority IN ('low','medium','high'))`, по умолчанию `medium` |
| `status`      | TEXT     | `CHECK(status IN ('pending','in_progress','done'))`, по умолчанию `pending` |
| `created_at`  | DATETIME | `DEFAULT CURRENT_TIMESTAMP` (UTC)                        |

```sql
CREATE TABLE IF NOT EXISTS tasks (
    id          INTEGER PRIMARY KEY,
    title       TEXT NOT NULL,
    description TEXT,
    priority    TEXT CHECK(priority IN ('low','medium','high')) DEFAULT 'medium',
    status      TEXT CHECK(status IN ('pending','in_progress','done')) DEFAULT 'pending',
    created_at  DATETIME DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX IF NOT EXISTS idx_tasks_status     ON tasks(status);
CREATE INDEX IF NOT EXISTS idx_tasks_priority   ON tasks(priority);
CREATE INDEX IF NOT EXISTS idx_tasks_created_at ON tasks(created_at);
```

## API

Базовый путь: `/api/tasks`. Тело запросов и ответов — JSON.

| Метод  | Путь                  | Описание                                   | Успех |
|--------|-----------------------|--------------------------------------------|-------|
| GET    | `/api/tasks`          | Список задач (фильтры и сортировка ниже)   | 200   |
| GET    | `/api/tasks/stats`    | Статистика для индикатора прогресса        | 200   |
| GET    | `/api/tasks/{id}`     | Одна задача                                | 200   |
| POST   | `/api/tasks`          | Создать задачу                             | 201   |
| PUT    | `/api/tasks/{id}`     | Полностью обновить задачу                  | 200   |
| PATCH  | `/api/tasks/{id}`     | Частично обновить (например, только статус) | 200  |
| DELETE | `/api/tasks/{id}`     | Удалить задачу                             | 204   |

**Параметры `GET /api/tasks`:**

| Параметр   | Значения                         | По умолчанию |
|------------|----------------------------------|--------------|
| `status`   | `pending`, `in_progress`, `done` | все          |
| `priority` | `low`, `medium`, `high`          | все          |
| `order`    | `desc` (новые первыми), `asc`    | `desc`       |

Пример: `GET /api/tasks?status=done&priority=high&order=asc`

**Тело `POST` / `PUT`:**

```json
{
  "title": "Сдать лабораторную",
  "description": "Web-Tech, лаба 5",
  "priority": "high",
  "status": "pending"
}
```

Обязательно только `title`; `priority` и `status` по умолчанию `medium` и `pending`.

**Ответ — задача:**

```json
{
  "id": 1,
  "title": "Сдать лабораторную",
  "description": "Web-Tech, лаба 5",
  "priority": "high",
  "status": "pending",
  "created_at": "2026-12-10 09:31:39"
}
```

**Ответ `GET /api/tasks/stats`:**

```json
{ "total": 4, "done": 2, "in_progress": 1, "pending": 1, "percent_done": 50 }
```

### Ошибки

Все ошибки приходят в одном формате:

```json
{
  "error": {
    "code": 400,
    "message": "Некорректные данные запроса",
    "details": ["Приоритет: допустимые значения — 'low', 'medium' or 'high'"]
  }
}
```

| Код | Когда                                                                  |
|-----|------------------------------------------------------------------------|
| 400 | Невалидное тело или параметры запроса: пустое название, неизвестный статус, лишнее поле, битый JSON |
| 404 | Задачи с таким `id` нет                                                |
| 500 | Непредвиденная ошибка сервера (подробности пишутся в лог)              |



## Офлайн-режим (PWA)

Приложение - PWA: его можно установить как программу (значок установки в адресной
строке Chrome/Edge) и открыть без сети.


