# Kittygram: контейнеры и CI/CD

Социальная сеть для фотографий котов. Бэкенд работает на Django REST Framework
и Gunicorn, фронтенд — на React, база данных — PostgreSQL 13.
Nginx принимает запросы на порту 9000, передаёт `/api/` и `/admin/` бэкенду,
раздаёт статику и загруженные фотографии.

Пользователи регистрируются и входят в приложение, просматривают карточки котов,
создают, редактируют и удаляют карточки. В карточке хранятся имя, цвет, год
рождения, фотография и достижения кота. Данные и фотографии сохраняются
при пересоздании контейнеров.

Цель проекта спринта — запуск приложения в Docker и автоматизация проверки
и публикации обновлений через GitHub Actions. В проверках используются Ruff,
тесты Django и Jest/React Testing Library для React.

## Локальный запуск

1. Создайте `.env` на основе `.env.example`. Задайте собственные
   `POSTGRES_PASSWORD` и `SECRET_KEY`. Для Docker оставьте `DB_HOST=db`.
2. Соберите и запустите контейнеры:

   ```bash
   docker compose up -d --build
   docker compose exec backend python manage.py migrate
   docker compose exec backend python manage.py collectstatic --noinput
   docker compose exec backend cp -r /app/collected_static/. /backend_static/static/
   ```

3. Откройте <http://localhost:9000>. Админка доступна по адресу
   <http://localhost:9000/admin/>. При необходимости создайте администратора:

   ```bash
   docker compose exec backend python manage.py createsuperuser
   ```

Контейнер frontend копирует сборку в общий том `static` и завершается с кодом 0.
Данные PostgreSQL сохраняются в `pg_data`, фотографии — в `media`.
Для остановки используйте `docker compose stop`; тома при этом сохраняются.

Для запуска опубликованных образов используйте
`docker compose -f docker-compose.production.yml up -d` и те же команды
миграции и сбора статики с параметром `-f docker-compose.production.yml`.

## GitHub Actions

Пуш в любую ветку запускает Ruff и готовые тесты Django и React.
Бэкенд проверяется на Python 3.9 и 3.10 — версиях, совместимых с зависимостями
шаблона. Workflow также проверяет форматирование Ruff и стиль pycodestyle.
После успешного прохождения обеих проверок в ветке `main` собираются
и публикуются образы:

- `zeni444/kittygram_backend:latest`;
- `zeni444/kittygram_frontend:latest`;
- `zeni444/kittygram_gateway:latest`.

После публикации всех трёх образов бот отправляет владельцу проекта уведомление
в Telegram с автором, сообщением и ссылкой на коммит.
Для workflow нужны секреты репозитория `DOCKER_USERNAME`,
`DOCKER_PASSWORD`, `TELEGRAM_TOKEN` и `TELEGRAM_TO`.

Исходный workflow находится в `.github/workflows/main.yml`, его копия для
проверки Практикумом — в `kittygram_workflow.yml`.
Пароли и токены не входят в репозиторий и Docker-образы.

## Проверки

Для автоматического форматирования и проверки Python-файлов перед коммитом:

```bash
pip install pre-commit==3.8.0
pre-commit install
```

Настройки хуков находятся в `.pre-commit-config.yaml`.

```bash
docker compose exec backend python manage.py test
docker compose run --rm frontend npm test -- --watchAll=false
```

Для проверок структуры проекта и опубликованных образов установите зависимости
из `backend/requirements.txt` в виртуальное окружение и выполните:

```bash
pytest tests/test_files.py tests/test_dockerhub_images.py
```

В `tests.yml` указаны фактические адреса локального запуска Kittygram и Taski.
В шаблоне также остались проверки `tests/test_connection.py`, которым нужны
публичные HTTPS-домены обоих проектов на одном сервере. Для их запуска
потребуется развернуть проекты на таком сервере и обновить адреса в `tests.yml`.

Автор: [ivango1232](https://github.com/ivango1232).
