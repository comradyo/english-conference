# Быстрый старт

## Требования

- Docker Engine или Docker Desktop;
- Docker Compose v2;
- доступ к SMTP-серверу для реальных email-уведомлений.

## Подготовка окружения

```bash
cd docker
cp .env_example .env
```

Минимально проверьте следующие значения:

```dotenv
MONGO_URI=mongodb://mongo:27017
MONGO_DB=eng_conference
WEB_ADMIN_EMAILS=admin@example.org

WEB_NOTIFICATION_EMAIL_SENDER=sender@example.org
WEB_NOTIFICATION_EMAIL_PASSWORD=your-password
WEB_NOTIFICATION_EMAIL_SMTP_HOST=smtp.example.org
WEB_NOTIFICATION_EMAIL_SMTP_PORT=465
WEB_NOTIFICATION_EMAIL_USE_SSL=true
```

Не используйте реальные пароль или токен в репозитории или примерах задач.

## Запуск

```bash
cd docker
docker compose --env-file .env -f compose.yaml up -d --build
docker compose --env-file .env -f compose.yaml ps
```

По умолчанию сервисы публикуются через `caddy`. Для локального прямого доступа временно раскомментируйте порт `web` в `docker/compose.yaml`:

```yaml
ports:
  - "80:8000"
```

После этого приложение будет доступно на `http://localhost`.

## Проверка готовности

Из compose-сети:

```bash
docker compose --env-file .env -f compose.yaml exec web curl -fsS http://localhost:8000/ready
```

Ожидаемый ответ:

```json
{"status":"ok"}
```

Внешний Caddy специально скрывает `/health` и `/ready` ответом `404`.

## Логи

```bash
docker compose --env-file .env -f compose.yaml logs -f web
docker compose --env-file .env -f compose.yaml logs -f checker
docker compose --env-file .env -f compose.yaml logs -f mailer
docker compose --env-file .env -f compose.yaml logs -f mongo-backup
```
