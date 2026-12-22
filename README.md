# Kittygram

## Описание

Kittygram — социальная сеть для любителей котиков. Пользователи регистрируются, добавляют своих котиков с фотографией, именем, цветом, годом рождения и списком достижений, а также смотрят котиков других участников.

Проект упакован в Docker-контейнеры и настроен на автоматическое тестирование и сборку образов через GitHub Actions: при каждом пуше код проверяется линтером и тестами, а после пуша в ветку `main` свежие образы публикуются на Docker Hub и в Telegram приходит уведомление.

## Стек технологий

- **Бэкенд:** Python 3.12, Django 5.1, Django REST Framework, Djoser, Gunicorn
- **Фронтенд:** React
- **База данных:** PostgreSQL 13
- **Инфраструктура:** Docker, Docker Compose, Nginx
- **CI/CD:** GitHub Actions, Docker Hub, Ruff, уведомления в Telegram

## Архитектура

Проект состоит из четырёх контейнеров:

| Контейнер | Образ | Назначение |
|---|---|---|
| `db` | `postgres:13` | База данных |
| `backend` | `kittygram_backend` | Django-приложение и API |
| `frontend` | `kittygram_frontend` | Собирает React-приложение и копирует его в общий volume |
| `gateway` | `kittygram_gateway` | Nginx: раздаёт статику и медиа, проксирует `/api/` и `/admin/` в backend |

Docker volumes:

- `pg_data` — данные PostgreSQL;
- `static` — статика фронтенда и админки (общий для backend, frontend и gateway);
- `media` — файлы, загруженные пользователями (общий для backend и gateway).

## Как развернуть проект локально

1. Клонировать репозиторий:

   ```bash
   git clone https://github.com/antoxarbl6ak/kittygram_final
   cd kittygram_final
   ```

2. Создать файл `.env` по образцу `.env.example` и заполнить его (см. раздел ниже):

   ```bash
   cp .env.example .env
   ```

3. Собрать и запустить контейнеры:

   ```bash
   docker compose up -d --build
   ```

   При запуске backend сам применяет миграции и собирает статику.

4. Создать суперпользователя (по желанию):

   ```bash
   docker compose exec backend python manage.py createsuperuser
   ```

Проект будет доступен по адресу http://localhost:9000/, админка — http://localhost:9000/admin/, API — http://localhost:9000/api/.

## Как развернуть проект на сервере

На сервере понадобятся только файлы `docker-compose.production.yml` и `.env` — образы скачиваются с Docker Hub:

```bash
sudo docker compose -f docker-compose.production.yml pull
sudo docker compose -f docker-compose.production.yml up -d
```

Внешний Nginx на сервере должен проксировать запросы на порт `9000`, передавая заголовок `Host`:

```nginx
location / {
    proxy_set_header Host $http_host;
    proxy_pass http://127.0.0.1:9000;
}
```

## Переменные окружения

| Переменная | Описание | Пример |
|---|---|---|
| `POSTGRES_DB` | Имя базы данных | `kittygram` |
| `POSTGRES_USER` | Пользователь базы данных | `kittygram_user` |
| `POSTGRES_PASSWORD` | Пароль пользователя базы данных | `kittygram_password` |
| `DB_HOST` | Хост базы данных (имя контейнера) | `db` |
| `DB_PORT` | Порт базы данных | `5432` |
| `SECRET_KEY` | Секретный ключ Django | случайная строка |
| `DEBUG` | Режим отладки | `False` |
| `ALLOWED_HOSTS` | Разрешённые хосты через запятую | `localhost,127.0.0.1,kittygram.example.com` |
| `USE_SQLITE` | `True` — использовать SQLite вместо PostgreSQL | `False` |
| `DOCKERHUB_USERNAME` | Логин на Docker Hub (для `docker-compose.production.yml`) | `username` |

## CI/CD

Workflow описан в `.github/workflows/main.yml` (его копия — `kittygram_workflow.yml` в корне).

При пуше в любую ветку:

- код бэкенда проверяется `ruff`;
- запускаются тесты бэкенда на Python 3.10, 3.11 и 3.12 с PostgreSQL;
- запускаются тесты фронтенда.

При пуше в ветку `main` дополнительно:

- собираются и публикуются на Docker Hub образы `kittygram_backend`, `kittygram_frontend` и `kittygram_gateway`;
- в Telegram приходит сообщение об успешном выполнении.

Для работы workflow в настройках репозитория (Settings → Secrets and variables → Actions) нужно добавить секреты:

| Секрет | Описание |
|---|---|
| `DOCKER_USERNAME` | Логин на Docker Hub |
| `DOCKER_PASSWORD` | Пароль или access token Docker Hub |
| `TELEGRAM_TO` | ID вашего Telegram-аккаунта |
| `TELEGRAM_TOKEN` | Токен Telegram-бота |

## Автор

Милонов Антон — [GitHub](https://github.com/antoxarbl6ak/)