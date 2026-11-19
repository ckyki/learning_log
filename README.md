# Learning Log

Веб-приложение на Django для ведения журнала обучения по различным темам.

## Запуск через Docker Compose

1. Создайте и заполните файл `.env` со следующими переменными:
   - `DJANGO_SECRET_KEY` — секретный ключ приложения
   - `DJANGO_DEBUG` — режим отладки (`False` для сервера)
   - `DJANGO_ALLOWED_HOSTS` — разрешённые хосты (например, `192.168.1.11,localhost,127.0.0.1`)
   - `DJANGO_CSRF_TRUSTED_ORIGINS` — доверенные источники (например, `http://192.168.1.11:20010`)
   - `DJANGO_USE_HTTPS` — использование HTTPS (`False` для работы по IP)
   - `SQLITE_PATH` — путь к файлу базы данных (`/app/data/db.sqlite3`)
   - `APP_BIND_IP` — IP для привязки порта (`0.0.0.0`)
   - `APP_PORT` — выделенный порт проекта

2. Запустите сборку и контейнер:
   ```bash
   docker compose up -d --build
   ```