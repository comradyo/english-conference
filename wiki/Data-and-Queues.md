# MongoDB и фоновые очереди

## Индексы web-сервиса

При старте `web` создаёт:

- уникальный индекс email пользователя;
- уникальный индекс token сессии;
- TTL-индекс для сессий;
- индекс `(owner_user_id, created_at)`;
- индекс `(email, created_at)` для заявок;
- индекс `(status, available_at, created_at)` для email-задач;
- уникальный индекс reset-token;
- TTL-индекс reset-токенов;
- индекс `(user_id, created_at)` reset-токенов.

## Схематические документы

### Пользователь

```text
{
  email,
  password_salt,
  password_hash,
  password_iterations,
  is_admin,
  created_at
}
```

Пароль хранится как PBKDF2-SHA256 с случайной солью. Значение итераций по умолчанию — 200 000.

### Сессия

```text
{
  token,
  user_id,
  created_at,
  expires_at
}
```

Сессии удаляются MongoDB TTL-индексом после истечения `expires_at`.

### Заявка

Основные поля:

```text
{
  owner_user_id,
  last_name,
  first_name,
  middle_name,
  place_of_study,
  department,
  place_of_work,
  job_title,
  phone,
  email,
  participation,
  section,
  publication_title,
  foreign_language_consultant,
  review_status,
  participation_status,
  publication_file,
  expert_opinion_file,
  review_file,
  publication_validation,
  comments,
  created_at,
  updated_at
}
```

Статусы и доступные форматы определены в `web/models.py`.

Файлы хранятся внутри документа в виде:

```text
{
  filename,
  content_type,
  data: Binary
}
```

## Очередь email

Коллекция `email_tasks` содержит задачи типов:

- `password_reset_email`;
- `registration_update_email`.

Документ задачи:

```text
{
  kind,
  status,
  attempts,
  last_error,
  available_at,
  created_at,
  updated_at,
  payload
}
```

Mailer claims задачи атомарно через `find_one_and_update`, увеличивая `attempts`. Задача с истёкшим processing-статусом считается зависшей и повторно claims через timeout.

При неуспехе состояние меняется на `retry` до исчерпания `MAILER_MAX_ATTEMPTS`, затем на `failed`.

## Очередь проверки публикаций

Checker claims записи по:

- наличию `publication_file.data`;
- отсутствию статуса проверки;
- статусу ожидания;
- зависшему `processing` с просроченным `started_at`.

Результат хранится в `publication_validation`:

```text
{
  status,
  summary,
  errors,
  checked_at,
  started_at,
  updated_at,
  last_error
}
```

Статусы находятся в двуязычном русскоязычном интерфейсе:

- `Ожидает проверки. Обновите вкладку через несколько секунд.`
- `Идёт проверка`
- `Ошибок не найдено`
- `Найдены замечания`
- `Ошибка проверки`
