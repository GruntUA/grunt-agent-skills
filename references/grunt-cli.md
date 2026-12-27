# Grunt CLI

Командний рядок для управління Ґрунт-проєктом та додатками.

> Використовуй `grunt` без повного шляху — CLI встановлено глобально.
> Повний список: `grunt --help`; довідка по групі: `grunt <group> --help`.

---

## Запуск сервера

```bash
grunt serve                    # backend (FastAPI :8000) + frontend (Vite :5173)
grunt serve --no-frontend      # тільки FastAPI
grunt serve --port 9000        # інший порт API
grunt serve --reload           # авто-перезапуск (увімкнено за замовчуванням)
grunt worker                   # воркер фонових задач (TaskIQ)
```

Після запуску:
- API: `http://localhost:8000`
- Swagger UI: `http://localhost:8000/api/docs`
- Frontend: `http://localhost:5173`

---

## Управління додатками

```bash
grunt app create <name> [--title --description --author --email --icon --module --depends-on --required-grunt --yes]  # scaffold в apps/; без терміналу нічого не питає
grunt app install <name>       # встановити додаток на сайт (DocTypes, fixtures, workspace)
grunt app uninstall <name>     # видалити додаток із сайту та очистити його дані
grunt app remove <name>        # прибрати додаток з bench: pip-пакет + apps/<name> → archive/apps/ (спершу uninstall на сайтах)
grunt app list                 # список встановлених додатків
grunt app doctor [name]        # перевірити/виправити структуру додатків
grunt app types [name] [--check]  # реєстр call: methods.generated.d.ts + .json з @grunt.whitelist (після зміни методу)
grunt codemod http-methods --app <name> [--dry-run|--candidates]  # method="POST" усім @whitelist без method=; --candidates — кандидати на GET
```

---

## База даних та схема

```bash
grunt migrate                  # синхронізувати схему: Alembic + system tables + DocType tables + fixtures
grunt migrate --dry-run        # показати SQL без виконання
grunt migrate --no-alembic     # пропустити Alembic-історію
grunt db migrate               # те саме, що grunt migrate
grunt db backup                # резервна копія (pg_dump або sqlite3)
grunt db trim-tables           # прибрати колонки, яких немає в метаданих DocType
```

Запускай `grunt migrate` після: оновлення фреймворку, встановлення додатків із DocType, змін у fixture-файлах.

---

## DocType

```bash
grunt doctype list             # список усіх зареєстрованих DocType
grunt doctype scaffold <Name>  # створити новий DocType із шаблонів
grunt doctype scaffold <Name> --child             # дочірній DocType (рядки поля Table)
grunt doctype scaffold <Name> --module m --create-module  # новий модуль-пакет m/ з doctypes/
grunt doctype sync <Name>      # перечитати JSON з диску та оновити БД
grunt doctype sync-types <Name># оновити auto-generated типи в контролері з JSON
```

`grunt doctype sync <Name>` — обов'язково після **будь-якої** зміни JSON DocType.

---

## Користувачі

```bash
grunt users create             # створити користувача
grunt users set-password       # змінити пароль
grunt users list               # список користувачів
```

---

## Сайти

```bash
grunt site create <name>       # створити сайт
grunt site list                # усі сайти в bench
grunt site use <name>          # активний сайт за замовчуванням для CLI
grunt site info                # конфігурація сайту
grunt site delete <name>       # видалити сайт та всі його дані
```

---

## Скіли додатків

```bash
grunt skills list              # локальні скіли з усіх додатків
grunt skills install [app]     # встановити скіли з додатку (симлінк)
grunt skills uninstall <name>  # прибрати встановлений скіл
```

---

## Тести та якість коду

```bash
grunt test                     # тести фреймворку
grunt test <app>               # тести конкретного додатку
grunt test <app> --doctype <Name>   # тести конкретного DocType
grunt lint                     # ruff (Python) + vue-tsc (TS/Vue)
```

---

## Оновлення та ініціалізація

```bash
grunt update                   # оновити фреймворк, додатки та залежності
grunt init                     # заглушка ініціалізації проєкту
grunt ui                       # керування shadcn-vue UI компонентами
```

---

## Конфігурація

Налаштування зчитуються з `.env` або змінних оточення:

```bash
DATABASE_URL=postgresql+asyncpg://user:pass@localhost/grunt_db
REDIS_URL=redis://localhost:6379/0     # без неї — in-memory брокер задач
SECRET_KEY=your-secret-key
DEBUG=true
```

---

## Оновлення коду та залежностей

```bash
grunt update                   # оновити код (git pull), рантайми в межах mise.toml, пакети рівно за lock-файлами, міграції
```

Версії самі по собі `grunt update` не міняє. Новіші пакети (і мажорні теж), мажорна версія Node.js
у `mise.toml` і компоненти shadcn-vue приходять щотижневим PR `build(deps): update dependencies`
від `.github/workflows/deps.yml` кожного репозиторію (додатки викликають workflow ядра). Після
його злиття — `grunt update`. Окремої команди для оновлення версій (колишні `grunt upgrade`,
`grunt release --deps`, `grunt ui update`) немає.

---

## Типовий workflow розробника

```bash
# 1. Запустити сервер
grunt serve

# 2. Після зміни DocType JSON
grunt doctype sync Customer

# 3. Після встановлення додатку / зміни fixtures / оновлення фреймворку
grunt migrate

# 4. Тести
grunt test
```
