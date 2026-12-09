# REST API та GruntApp SDK

## GruntApp SDK

Основний API для розробників додатків. Доступний у контролерах, хуках та серверних скриптах.

```python
import grunt
```

---

## Document CRUD

> **Клас — для відомого DocType, назва — для рантайму.** DocType, відомий у коді, читаємо
> класом контролера — рядки типізовані, IDE і pyright знають поля:
>
> ```python
> inv = await Invoice.get_doc("INV-0001")          # право read, приховані поля, 404
> inv = await Invoice.find_doc(name)               # None замість 404
> rows = await Invoice.get_list(filters={"status": "Open"}, fields=["name", "amount"])
> rows = await grunt.db.get_all(Invoice, fields=["name", "amount"])   # без прав і хуків
> ```
>
> Рядок списку тримає лише поля з `fields=` і без дочірніх таблиць: інше поле → `AttributeError`,
> зберегти такий рядок не можна (для цього — `get_doc`). Дочірні таблиці документа — список
> дочірніх контролерів (`inv.items[0].qty`), коли блок типів каже `list[InvoiceItem]`.
> Фасад за назвою (`grunt.get_doc("Invoice", …)`, `grunt.get_list(…)`) — для DocType, відомого
> лише в рантаймі (api/v1, MCP, звіти), і для форми API (`__label`, ISO-дати, завжди `name`).
> Він повертає `AttrDict` (`dict` з атрибутним доступом: `doc.amount`; відсутній ключ →
> `AttributeError`; поле з назвою методу `dict` — `items`, `values`, `keys`, `get`… —
> читаємо як `doc["items"]`). Наявний код переводить на класи `grunt codemod typed-rows`
> (`--dry-run`, `--keep-errors` — лишити файл переписаним і довести помилки pyright руками).

### grunt.get_doc(doctype, id_or_name)

Отримати один документ за ID або name.

```python
invoice = await grunt.get_doc("Invoice", "INV-0001")
print(invoice.amount)
print(invoice.customer)
```

### grunt.new_doc(doctype, data)

Створити новий документ (запускає всі lifecycle hooks).

```python
order = await grunt.new_doc(
    "Order",
    {
        "customer": "CUST-001",
        "status": "Чернетка",
        "amount": 1500.0,
    },
)
print(order.name)
```

### grunt.save_doc(doctype, id_or_name, data)

Оновити існуючий документ. Часткове оновлення — поля, яких немає в `data`, не змінюються.

```python
await grunt.save_doc("Order", order["id"], {"status": "Підтверджено"})
```

### grunt.delete_doc(doctype, id_or_name)

Видалити документ (запускає `before_delete` / `after_delete` hooks).

```python
await grunt.delete_doc("TempLog", log_id)
```

### grunt.get_list(doctype, *, filters, fields, limit, page, order_by, order, search)

Отримати список документів.

```python
open_orders = await grunt.get_list(
    "Order",
    filters={"status": "Відкрите", "amount__gte": "1000"},
    fields=["id", "name", "customer", "amount", "status"],
    limit=50,
    order_by="created_at",
    order="desc",
)
```

**Оператори фільтрів:**

| Оператор | Приклад | Значення |
|----------|---------|---------|
| (немає) | `{"status": "Active"}` | Рівно |
| `__gte` | `{"amount__gte": "100"}` | >= |
| `__lte` | `{"amount__lte": "1000"}` | <= |
| `__gt` | `{"date__gt": "2024-01-01"}` | > |
| `__lt` | `{"date__lt": "2024-12-31"}` | < |
| `__like` | `{"name__like": "%Іван%"}` | LIKE |

### grunt.count(doctype, *, filters)

Порахувати кількість документів.

```python
total = await grunt.count("Order", filters={"status": "Відкрите"})
```

### grunt.bulk_insert(doctype, records)

Масове створення без hooks (швидко, для імпорту даних).

```python
ids = await grunt.bulk_insert(
    "LogEntry",
    [
        {"level": "info", "message": "Запуск"},
        {"level": "info", "message": "Завершення"},
    ],
)
```

### grunt.bulk_update(doctype, filters, values)

Масове оновлення одним запитом до БД (без hooks).

```python
count = await grunt.bulk_update(
    "Order",
    filters={"status": "Чернетка"},
    values={"status": "Скасовано"},
)
```

---

## Сповіщення та real-time

### grunt.notify(users, subject, message, doctype, doc_id, push)

Створити постійне дзвіночок-сповіщення (зберігається в БД).

```python
await grunt.notify(
    users=["manager@company.com", "director@company.com"],
    subject="Нове замовлення потребує підтвердження",
    message=f"Замовлення #{order['name']} від {order['customer']} чекає на схвалення.",
    doctype="Order",
    doc_id=order["id"],
)
```

### grunt.publish(user, event, data, message, type)

Відправити миттєве WebSocket повідомлення одному користувачу.

```python
await grunt.publish(
    user=grunt.get_user().email,
    event="msgprint",
    message="Документ успішно збережено",
    type="success",  # "success" | "error" | "warning" | "info"
)
```

### grunt.broadcast(event, data, message, type)

Відправити повідомлення **всім** підключеним користувачам.

```python
await grunt.broadcast(
    event="system_alert",
    message="Заплановане технічне обслуговування о 22:00",
    type="warning",
)
```

---

## Сесія користувача

```python
grunt.get_user().email  # email поточного користувача
grunt.get_user().full_name  # повне ім'я
grunt.get_user().role_names  # список ролей ["Manager", "Sales"]
grunt.get_user().has_role("System Manager")  # чи є суперадміном

# Перевірка ролей (будь-яка з перелічених)
grunt.get_user().has_role("Manager", "Director")  # True або False
```

---

## Помилки

### grunt.throw(message, title=None)

Генерує HTTP 422 з user-facing повідомленням.

```python
if self.amount <= 0:
    grunt.throw("Сума має бути більше нуля", title="Помилка валідації")
```

---

## Метадані

### grunt.get_meta(doctype)

Повертає Pydantic модель DocType з усіма полями.

```python
meta = await grunt.get_meta("Invoice")
field_names = [f.fieldname for f in meta.fields]
link_fields = [f for f in meta.fields if f.fieldtype == "Link"]
```

---

## Переклад

### grunt._(source)

Перекласти рядок відповідно до локалі поточного запиту.

```python
msg = grunt._("Document saved")
```

---

## REST API endpoints — два санкціоновані транспорти

**1. REST `/api/v1/docs/{doctype}(/{id})`** — ЛИШЕ 5 базових CRUD-операцій, більше нічого:

```
GET    /api/v1/docs/{doctype}             → список документів
POST   /api/v1/docs/{doctype}             → створити документ
GET    /api/v1/docs/{doctype}/{id}        → отримати документ
PUT    /api/v1/docs/{doctype}/{id}        → оновити документ
DELETE /api/v1/docs/{doctype}/{id}        → видалити документ (204, без тіла)
```

Працює "з коробки" для будь-якого зареєстрованого DocType — не пиши власний CRUD-роутер.

**2. RPC `/api/v1/method/{dotted.path}`** — усе інше: будь-яка дія, що не є одним із 5 verbs вище (коментарі, bookmark, версії, дерево, workflow-переходи, link-search, bulk-операції, експорт/друк, крос-доктайп пошук, звіти тощо). `dotted.path` — це Python import-path до функції, або `module.Class.method` для staticmethod/classmethod (диспетчер підтримує обидва). Кожен метод сам оголошує своє HTTP-дієслово — див. «Дієслово методу» нижче.

**Ніколи не вигадуй дієслово-екшен у шляху `/docs/{doctype}/щось`** (`bulk-delete`, `tree/move/{id}` тощо) — це завжди RPC whitelisted-метод, не REST-роут.

**Дженерик (крос-доктайп) операції над документом** — не прив'язані до одного конкретного DocType — whitelisted-функції в `grunt.api.v1.document` (модуль на ділянку: `tree`, `links`, `export`, `history`, `collaboration`, `workflow`, `meta`): `grunt.api.v1.document.tree.get_tree`, `grunt.api.v1.document.links.link_search`, `grunt.api.v1.document.export.print` тощо. Клас `Document` HTTP-методів не має — шар документа не імпортує сервісів, якими ці операції користуються. Операція, специфічна для ОДНОГО DocType (напр. запуск збереженого `Report`) — у контролері ЦЬОГО доктайпу: `grunt.reports.doctypes.Report.report.run`, за тим самим патерном що й `grunt.activity.doctypes.ActivityLog.activity_log.list_activity`.

### Дієслово методу

`method=` у `@grunt.whitelist` обов'язковий: одна функція — одне дієслово. Інше дієслово → `405` із заголовком `Allow`.

```python
@grunt.whitelist(method="GET")
async def order_total(order_id: str) -> float: ...

@grunt.whitelist(method="POST", perm="crm.manage_orders")
async def approve_order(order_id: str) -> Order: ...

@grunt.whitelist(method="DELETE")
async def remove_bookmark(name: str) -> None: ...
```

| Дієслово | Коли | Аргументи |
|---|---|---|
| `GET` | лише читає, нічого видимого користувачу не змінює (лог, кеш, ліниво створене значення за замовчуванням — не рахуються) | query string |
| `POST` | створює, запускає дію, надсилає, імпортує | JSON-тіло |
| `PUT` | замінює цілий запис, який клієнт уже має | JSON-тіло |
| `DELETE` | видаляє | query string |

- Читання з довгими (документ, скрипт, дерево фільтрів) або секретними (паролі, токени) аргументами лишається `POST`: query потрапляє в логи й має ліміт довжини.
- Список/об'єкт у `GET`/`DELETE` — JSON-текстом у query, диспетчер його розбирає. `HEAD` = `GET`.
- **Не розгалужуй тіло за дієсловом** — читання й запис = дві функції (`get_settings` / `save_settings`).
- `session_cookie=True` — лише з `method="GET"`.
- Кортеж `method=("GET", "POST")` — тільки для URL, який тримає хтось інший (посилання в уже надісланих листах, one-click unsubscribe). Перше дієслово — те, яке шле клієнт.
- **Server Script** типу *API*: поле **HTTP Method** (за замовчуванням `POST`); файл скрипта — рядок-заголовок `# HTTP Method: GET`.
- Наявний додаток: `grunt codemod http-methods --app my_app [--dry-run]` ставить `method="POST"` усім `@whitelist` без нього; `--candidates` показує `get_*`/`list_*`…, які варто перевести на `GET`.

**Виклик з клієнта — `call`.** Desk і фронтенд додатка: `import { call, ApiError } from '@/core/api/call'` (у застосунку — саме `/call`: індекс `@/core/api` тягне стори, і специ desk/ падають у jsdom); `await call('my_app.api.order_total', { order_id })` — сам бере дієслово з реєстру, кладе аргументи в query або тіло, повертає розгорнутий результат, помилку кидає як `ApiError` (`status`, `code`, `message`). Не пиши `client.post('/api/v1/method/...')` руками — сире `client` лише для завантаження файлів (multipart), посилань на скачування й запитів до входу. У клієнтських скриптах те саме — `grunt.call(name, args)` (об'єктної форми `{method, args}` більше нема).

**Не дублюй контекст модуля в імені функції**, але не йди в іншу крайність — голе `get`/`move`/`search` занадто загальне: `tree.get_tree`/`tree.move_tree_node`, `links.link_search`, `workflow.apply_workflow_transition`. Прибирай слово лише коли нічого не втрачається: `history.get_versions`/`get_activity_log`/`get_timeline`, `collaboration.get_comments`/`add_comment`, `meta.get_backlinks`.

### Query параметри для GET list (REST)

```
?page=1&per_page=20
?sort_by=name&sort_order=asc
?filter[status]=active
?filter[amount__gte]=1000
?fields=id,name,status,customer
?search=ключове+слово
```

Для RPC-методів еквівалент фільтрів — один kwarg `filters: dict[str, Any] | None` (JSON-об'єкт, а не bracket-style query) — диспетчер сам JSON-парсить значення, що виглядають як об'єкт/масив.

### Конверт відповіді

Завжди через `ok()`/`ok_list()`/`error_body()` (`grunt/api/v1/schemas/response.py`) — `{"success": true, "data": ...}` / `{"success": false, "error": {...}}`. Диспетчер `/api/v1/method/...` сам обгортає результат whitelisted-функції — сама функція повертає сирі дані, без `ok(...)`. Виняток — бінарні/стрімінгові відповіді (export/print): повертаються сирим `Response`/`StreamingResponse`, диспетчер форвардить їх без обгортки.

**Типи й реєстр для `call`.** `grunt app types` генерує з whitelisted-методів (шлях, дієслово, параметри, анотація повернення) два файли: `methods.generated.d.ts` — інтерфейс `GruntMethods` (автодоповнення імені, перевірка аргументів, тип результату) і `methods.generated.json` — дієслова, які `call` читає під час роботи. Ядро: `frontend/src/core/scripting/` (тест `tests/test_typegen.py` падає, якщо застаріли), додаток: `<app>/<module>/`. Запускай після кожної зміни методу; метод, якого нема в реєстрі (Server Script, незгенерований додаток), `call` шле `POST` і після `405` один раз повторює з дієсловом з `Allow`. Точність = точність анотації: повертай `TypedDict`/dataclass/pydantic замість `dict[str, Any]`, щоб результат мав поля.

**Контролер у відповіді.** Whitelisted-метод може повернути контролер (`-> Employee`, також усередині dict/list) — диспетчер віддає `doc.as_dict()` (поля DocType + `doctype`, `name`, `owner`, `created_at`, `modified_at`, `modified_by`), а `grunt app types` будує TS-інтерфейс з анотацій `sync-types`. Приховані правами поля `get_doc` уже вирізав; контролер з `system_context` піде як є — відповідальність методу. Параметр з типом контролера (`user: User | None = None`) — лише для Python-викликів: через HTTP диспетчер відповідає 422, у типах його нема.

### Приклад запиту

```bash
curl -H "Authorization: Bearer <token>" \
  "http://localhost:8000/api/v1/docs/Order?filter[status]=Відкрите&per_page=10"

curl -H "Authorization: Bearer <token>" \
  "http://localhost:8000/api/v1/method/grunt.api.v1.document.tree.get_tree?doctype=Category"
```

---

## WebSocket

```
WS /api/v1/ws/{doctype}/{id}
```

**Отримувані події:**

```json
{"event": "doc_change", "data": {...}}
{"event": "workflow_transition", "data": {"from": "Draft", "to": "Active"}}
{"event": "notification", "data": {...}}
```

**Відправка дій:**

```json
{"action": "subscribe", "doctype": "Order"}
{"action": "unsubscribe"}
```
