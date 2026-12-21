# Конфигурация

Полный шаблон находится в `docker/.env_example`.

## MongoDB

| Переменная | Назначение | По умолчанию |
|---|---|---|
| `MONGO_URI` | URI MongoDB | `mongodb://mongo:27017` |
| `MONGO_DB` | база данных | `eng_conference` |
| `MONGO_COLLECTION` | legacy-коллекция submissions | `submissions` |
| `WEB_USERS_COLLECTION` | аккаунты | `web_users` |
| `WEB_REGISTRATIONS_COLLECTION` | заявки | `conference_registrations` |
| `WEB_MAINTENANCE_COLLECTION` | настройки обслуживания | `web_maintenance` |
| `WEB_EMAIL_TASKS_COLLECTION` | очередь писем | `email_tasks` |
| `WEB_PASSWORD_RESET_TOKENS_COLLECTION` | одноразовые reset-токены | `password_reset_tokens` |
| `WEB_SESSIONS_COLLECTION` | cookie-сессии | `web_sessions` |

## Web и авторизация

| Переменная | Назначение | По умолчанию |
|---|---|---|
| `WEB_SESSION_COOKIE_NAME` | имя cookie сессии | `conference_session` |
| `WEB_SESSION_TTL_HOURS` | срок жизни сессии | `168` |
| `WEB_PASSWORD_RESET_TTL_MINUTES` | срок reset-токена | `30` |
| `WEB_ADMIN_EMAILS` | список администраторов через запятую | пусто |
| `WEB_CHECKER_API_URL` | endpoint предварительной проверки | `http://checker-api:8000/validate` |
| `WEB_CHECKER_API_TIMEOUT_SEC` | timeout HTTP-проверки | `30` |

Администратор определяется из email. При загрузке пользователя `is_admin` автоматически приводится в соответствие со списком `WEB_ADMIN_EMAILS`.

## Mailer

| Переменная | Назначение | По умолчанию |
|---|---|---|
| `WEB_NOTIFICATION_EMAIL_SENDER` | sender и SMTP login | пусто в compose, может быть переопределён |
| `WEB_NOTIFICATION_EMAIL_PASSWORD` | пароль SMTP | пусто |
| `WEB_NOTIFICATION_EMAIL_SMTP_HOST` | SMTP-хост | `smtp.yandex.ru` |
| `WEB_NOTIFICATION_EMAIL_SMTP_PORT` | SMTP-порт | `465` |
| `WEB_NOTIFICATION_EMAIL_USE_SSL` | SSL вместо STARTTLS | `true` |
| `MAILER_POLL_INTERVAL_SEC` | интервал опроса очереди | `5` |
| `MAILER_RETRY_DELAY_SEC` | задержка повторной попытки | `60` |
| `MAILER_PROCESSING_TIMEOUT_SEC` | timeout зависшей задачи | `300` |
| `MAILER_MAX_ATTEMPTS` | максимальное число попыток | `5` |

При отсутствии конфигурации mailer помечает задачу ошибкой до исчерпания попыток.

## Checker

| Переменная | Назначение | По умолчанию |
|---|---|---|
| `CHECKER_POLL_INTERVAL_SEC` | интервал опроса MongoDB | `5` |
| `CHECKER_PROCESSING_TIMEOUT_SEC` | timeout проверки | `300` |

## Backup

| Переменная | Назначение | По умолчанию |
|---|---|---|
| `MONGO_BACKUP_HOST_DIR` | каталог хоста для архивов | `../mongo-backups` |
| `MONGO_BACKUP_INTERVAL_SEC` | интервал бэкапа | compose: `86400` |
| `MONGO_BACKUP_FILE_PREFIX` | префикс имени файла | `mongo` |
| `MONGO_BACKUP_KEEP_LAST` | количество сохраняемых архивов | `14` |

Формат архива:

```text
<prefix>-YYYYMMDDTHHMMSSZ.archive.gz
```
