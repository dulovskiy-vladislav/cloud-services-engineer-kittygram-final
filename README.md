#  Как работать с репозиторием финального задания

## Что нужно сделать

Настроить запуск проекта Kittygram в контейнерах и CI/CD с помощью GitHub Actions

## Как проверить работу с помощью автотестов

В корне репозитория создайте файл tests.yml со следующим содержимым:
```yaml
repo_owner: ваш_логин_на_гитхабе
kittygram_domain: полная ссылка (http://<ip-адрес вашей ВМ>:<порт gateway>) на ваш проект Kittygram
dockerhub_username: ваш_логин_на_докерхабе
```

Скопируйте содержимое файла `.github/workflows/main.yml` в файл `kittygram_workflow.yml` в корневой директории проекта.

Для локального запуска тестов создайте виртуальное окружение, установите в него зависимости из backend/requirements.txt и запустите в корневой директории проекта `pytest`.

## Чек-лист для проверки перед отправкой задания

- Проект Kittygram доступен по ссылке, указанной в `tests.yml`.
- Пуш в ветку main запускает тестирование и деплой Kittygram, а после успешного деплоя вам приходит сообщение в телеграм.
- В корне проекта есть файл `kittygram_workflow.yml`.


---

## Kittygram: контейнеры и CI/CD

Стек: Django + DRF (gunicorn), PostgreSQL 13, React, Nginx (gateway).

- Локальный запуск: `cp .env.example .env && docker compose up --build`, сайт — <http://localhost:9000>.
- Прод: `docker-compose.production.yml` (образы с Docker Hub, без `build`).
- CI/CD: `.github/workflows/main.yml` (копия — `kittygram_workflow.yml`):
  flake8 + тесты → сборка и push образов → деплой по SSH (migrate, collectstatic) → автотесты → уведомление в Telegram.
- Подготовка ВМ и список GitHub Secrets — в файле `VM_SETUP.md`.
