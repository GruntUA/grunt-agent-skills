# Новий додаток на Ґрунт

Виконуй кроки **по порядку**. Не пропускай жоден.

> [!IMPORTANT]
> **Принцип "Everything is a DocType"**: Твій додаток має бути побудований навколо DocTypes. Бізнес-логіка в контролерах доктайпів, сторінки — як доктайпи, UI — налаштовується через метадані.

## Чеклист

```
- [ ] Крок 1: Підтвердити apps/ директорію
- [ ] Крок 2: Scaffold нового додатку
- [ ] Крок 3: Визначити DocType
- [ ] Крок 4: Sync DocType з БД
- [ ] Крок 5: Додати бізнес-логіку (контролери, хуки)
- [ ] Крок 6: Запустити та перевірити
```

---

## Крок 1: Підтвердити apps/ директорію

```bash
ls apps/
```

Якщо команда успішна — ти в правильному місці (корінь grunt-bench або проєкт).

Якщо `apps/` не існує — перевір, чи є ти в корені Ґрунт-проєкту:

```bash
ls apps/ sites/
```

Не запускай нічого додаткового для перевірки.

---

## Крок 2: Scaffold нового додатку

Лише командою, з прапорцями на кожне питання (без терміналу або з `--yes`
команда нічого не питає, а для пропущеного бере типові значення):

```bash
grunt app create my_crm \
  --title "CRM" \
  --description "Клієнти й угоди" \
  --icon handshake \
  --depends-on letter,hrm \
  --required-grunt ">=0.27"
```

| Прапорець | Типово |
|---|---|
| `--title` | з назви (`my_crm` → `My Crm`) |
| `--description` | `<title> — Grunt app` |
| `--author`, `--email` | `git config user.name` / `user.email` (немає → помилка) |
| `--icon` | `package` (назва Lucide) |
| `--module` | назва додатка |
| `--depends-on` | порожньо; повторюваний або через кому |
| `--required-grunt` | `>=<мажор.мінор ядра>`; `''` — будь-яка версія. Залежиш від невипущеного ядра (develop `0.26.1.devN`) → `>=0.26.1.dev0`, після випуску ядра — справжня версія |
| `--no-git`, `--dest`, `--yes` | git init з першим комітом; `apps/`; питати те, чого нема в прапорцях |

**Не відповідай на питання через `printf`/stdin.** Чого команда не вміє — це
прогалина CLI: виправ ядро, а не допиши файли руками.

Команда створить `apps/my_crm/`:

```
apps/my_crm/
├── pyproject.toml        ← пакет + маніфест додатку ([tool.grunt])
├── install.py
├── README.md
├── .gitignore
├── tests/conftest.py     ← make_app_fixtures (grunt.testkit)
└── my_crm/               ← Python-пакет модуля (== назва модуля, типово == name)
    ├── __init__.py
    ├── hooks.py          ← doc_events, scheduler_events, …
    ├── tasks.py          ← фонові задачі
    ├── routes.py         ← APIRouter → /api/v1/app/my_crm
    ├── doctypes/
    ├── fixtures/
    └── templates/
```

Далі:

```bash
grunt app install <name>     # реєструє додаток на сайті, вантажить DocTypes/fixtures
```

### Решта каркаса — теж командами

```bash
grunt doctype scaffold Deal --app my_crm --field "title:Data:Назва" --field "amount:Currency"
grunt doctype scaffold CrmSettings --app my_crm --singleton --label "Налаштування CRM" \
  --field "enabled:Check:Увімкнено"          # налаштування (singleton, без поля name)
grunt app add api --app my_crm               # my_crm/api.py — @whitelist(method=...)-методи
grunt app add frontend --app my_crm          # tsconfig.json для desk/ (замість jsconfig.json)
grunt app add file-source scanner --app my_crm --label "Зі сканера" --icon scan-line --wide
                                             # file_sources/scanner.ts + desk/ScannerDialog.vue
```

`--field` — `NAME:TYPE[:LABEL]` (тип перевіряється); options/default/description —
далі в JSON або в Конструкторі. Без `--force` команди нічого не перезаписують.
Нової частини каркаса, якої немає серед команд, руками не пиши — це прогалина CLI.

### Маніфест — pyproject.toml

Окремого app.json немає. Назва, опис, автори — стандартний `[project]`; решта — `[tool.grunt]` (його наявність і робить теку додатком):

```toml
[project]
name = "my_crm"
dynamic = ["version"]
description = "Customer Relationship Management"
authors = [{ name = "Your Name", email = "you@example.com" }]

[tool.grunt]
title = "My CRM"
depends_on = []                 # назви або { name = "cms", url = "https://..." }
# required_grunt = ">=0.5"
# modules = ["my_crm"]          # типово [<назва теки>]
```

Читати в коді — `grunt.apps.manifest.read_manifest(app_dir)` / `is_app(app_dir)`. Версії в маніфесті немає — вона з git-тегів `vX.Y.Z` (`grunt release --app <name>`), без тегів `0.1.devN+g<hash>`. Іконка (Lucide-назва) і колір — у записі AppMenu в `fixtures/00_workspace.json`; без `color` колір підбирається з палітри за назвою.

---

## Крок 3: Визначити DocType

Створи теку `apps/<name>/<name>/doctypes/<DocTypeName>/` з файлом `<DocTypeName>.json`.

Мінімальний приклад:

```json
{
  "name": "Customer",
  "label": "Клієнт",
  "module": "my_crm",
  "title_field": "full_name",
  "fields": [
    {
      "fieldname": "full_name",
      "label": "Повне ім'я",
      "fieldtype": "Data",
      "required": true,
      "in_list_view": true
    },
    {
      "fieldname": "email",
      "label": "Email",
      "fieldtype": "Data",
      "in_list_view": true
    },
    {
      "fieldname": "status",
      "label": "Статус",
      "fieldtype": "Select",
      "options": "Лід\nКлієнт\nНеактивний",
      "in_list_view": true
    }
  ],
  "permissions": [
    {"role": "Sales", "actions": ["read", "write", "create", "print", "share"]}
  ]
}
```

Докладніше про типи полів та структуру DocType → [doctypes.md](./doctypes.md)

---

## Крок 4: Sync DocType з БД

```bash
grunt doctype sync Customer
```

Це автоматично:
- Генерує Alembic міграцію
- Застосовує її до БД
- Реєструє DocType в реєстрі

**Правила:**
- Завжди передавай точну назву DocType (PascalCase)
- Після sync НЕ потрібно перевіряти схему в БД вручну — output команди є джерелом правди
- Якщо sync падає з помилкою в JSON — виправ файл, потім повтори sync

---

## Крок 5: Додати бізнес-логіку

### Контролер (поряд із JSON файлом)

```python
# apps/my_crm/my_crm/doctypes/Customer/customer.py
from grunt.document.base import Document


class Customer(Document):
    async def validate(self) -> None:
        if self.email and "@" not in self.email:
            grunt.throw("Невірна адреса email")

    async def after_insert(self) -> None:
        await grunt.notify(
            users=[grunt.get_user().email],
            subject=f"Новий клієнт: {self.full_name}",
            message=f"Клієнт {self.full_name} додано до системи.",
            doctype="Customer",
            doc_id=self.id,
        )
```

Докладніше → [controllers.md](./controllers.md)

### Хук (глобальна подія)

```python
# apps/my_crm/my_crm/hooks.py
from grunt.hooks import on_doc


@on_doc("Customer", "after_insert")
async def on_customer_insert(doc, user, **kwargs):
    await grunt.publish(
        user=user.email,
        event="msgprint",
        message=f"Ласкаво просимо, {doc['full_name']}!",
        type="success",
    )
```

Докладніше → [hooks.md](./hooks.md)

---

## Крок 6: Запустити та перевірити

```bash
grunt serve
```

Або тільки backend:

```bash
grunt serve --no-frontend
```

Перевір API:

```
GET http://localhost:8000/api/v1/docs/Customer
POST http://localhost:8000/api/v1/docs/Customer
```

Swagger UI: `http://localhost:8000/docs`
