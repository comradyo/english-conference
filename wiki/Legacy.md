# Legacy-компоненты

Каталоги `app/` и `worker/` сохранены для совместимости со старым сценарием приёма заявок через Tilda. В активном `docker/compose.yaml` оба сервиса закомментированы и по умолчанию не запускаются.

## app

FastAPI-сервис принимает webhook Tilda на:

```text
POST /tilda/webhook
```

Он поддерживает JSON и form-data, проверяет ключ из заголовка и сохраняет документ в MongoDB. Настройки находятся в `app/core/config.py`.

Основные переменные legacy-сервиса:

- `TILDA_API_KEY_NAME`;
- `TILDA_API_KEY_VALUE`;
- `MONGO_URI`;
- `MONGO_DB`;
- `MONGO_COLLECTION`.

Тестовый ping `test=test` обрабатывается сервисом после проверки ключа.

## worker

Worker читает записи legacy-коллекции и скачивает связанные файлы с Яндекс.Диска.

Основная схема задачи:

```text
{
  locked_at,
  lock_owner,
  attempts,
  result,
  file_local_path
}
```

Legacy-переменные:

- `POLL_INTERVAL_SEC`;
- `LOCK_TIMEOUT_SEC`;
- `MAX_ATTEMPTS`;
- `DOWNLOAD_DIR`;
- `WORKER_ID`;
- `YANDEX_API_URL`;
- `YANDEX_API_TOKEN`;
- `YANDEX_DISK_PATH`.

Файл загружается в volume `downloads`, смонтированный в `/data/downloads`.

## Не путать с текущей системой

Legacy-сценарий использует коллекцию `submissions`. Текущий личный кабинет использует в первую очередь `conference_registrations`, `web_users`, `email_tasks` и связанные коллекции.

Legacy-сервисы не участвуют в новой форме регистрации и не вызывают текущий checker publications API.
