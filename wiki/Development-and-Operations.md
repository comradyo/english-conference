# Разработка и эксплуатация

## Структура репозитория

```text
web/       личный кабинет, админка, формы и локализация
checker/   проверка .docx, validation API и фоновой воркер
mailer/    SMTP-worker и email-очередь
backup/    скрипт резервного копирования
docker/    compose-файл, Dockerfiles, Caddy и .env-шаблон
app/       legacy Tilda webhook API
worker/    legacy скачивание и обработка файлов
helpers/   служебные скрипты
.github/   CI и публикация Docker-образов
wiki/      исходники этой wiki
```

## Локальные тесты

Тесты запускаются отдельно для checker и web:

```bash
python -m pip install -r checker/requirements.txt pytest
pytest checker/tests -q

python -m pip install -r web/requirements.txt pytest
pytest web/tests -q
```

CI использует Python 3.14 и запускает те же наборы.

## Docker-сборка образов

Основные сервисные образы собираются через `docker compose`:

```bash
cd docker
docker compose --env-file .env -f compose.yaml build
docker compose --env-file .env -f compose.yaml up -d
```

GitHub Actions публикует на Docker Hub:

- `artluz/eng-conference-web`;
- `artluz/eng-conference-mailer`;
- `artluz/eng-conference-checker`;
- `artluz/eng-conference-mongo-backup`.

## Проверка статуса

```bash
docker compose --env-file .env -f compose.yaml ps
docker compose --env-file .env -f compose.yaml logs --tail=200 web
docker compose --env-file .env -f compose.yaml logs --tail=200 checker
docker compose --env-file .env -f compose.yaml logs --tail=200 mailer
```

## MongoDB

Подключение к MongoDB из compose-сети:

```bash
docker compose --env-file .env -f compose.yaml exec mongo mongosh
```

Полезные запросы:

```javascript
use eng_conference
show collections

db.conference_registrations
  .find()
  .sort({created_at: -1})
  .limit(5)

db.email_tasks
  .find({status: {$in: ["pending", "retry", "processing", "failed"]}})

db.web_sessions
  .find()
  .limit(10)
```

## Частые проблемы

### Web отвечает 503 ready

- проверьте состояние MongoDB;
- проверьте `MONGO_URI`;
- проверьте логи `mongo` и `web`.

### Проверка `.docx` не завершается

- проверьте логи `checker`;
- проверьте поле `publication_validation.started_at`;
- проверьте `CHECKER_PROCESSING_TIMEOUT_SEC`;
- проверьте, что публикация действительно сохранена как `publication_file.data`.

### Email остаётся в retry или failed

- проверьте все `WEB_NOTIFICATION_EMAIL_*`;
- проверьте возможность доступа к SMTP-хосту;
- проверьте логи `mailer`;
- проверьте поле `last_error` задачи.

### Не создаются backup-файлы

- проверьте bind-mount `MONGO_BACKUP_HOST_DIR`;
- проверьте права записи на хост-каталог;
- проверьте логи `mongo-backup`;
- проверьте доступность MongoDB.

Типовой setup Linux для каталога бэкапов:

```bash
mkdir -p /path/to/mongo-backups
chown -R 999:999 /path/to/mongo-backups
chmod -R 775 /path/to/mongo-backups
```
