# Інтеграції: дані ззовні в документи

Інтеграція (синхронізація з іншою системою) не пише в документи напряму через
`grunt.db.bulk_update` і не тримає розбіжності в окремому DocType застосунку.
Вона передає значення ядру, а ядро вирішує, що записати, а що запропонувати людині.

## 1. Оголоси, які поля застосунок може писати — `field_sources`

`<app>/hooks.py`:

```python
field_sources = {
    "Employee": {
        "idoc_login": "fill",     # заповнює, поки порожнє
        "birth_date": "fill",
        "position": "suggest",    # лише пропонує
        "status": "suggest",
        "dismissal_date": "suggest",
    },
}
```

| Режим | Поведінка |
|-------|-----------|
| `own` | застосунок — джерело правди: пише, якщо відрізняється; у формі поле лише для читання з підказкою «Заповнює інтеграція …» |
| `fill` | пише, поки поле порожнє; якщо людина вже заповнила інше — пропозиція зміни |
| `suggest` | завжди лише пропозиція (`ChangeSuggestion`), людина приймає її у формі |

- Поле без оголошення інтеграція не змінює (`ValueError` у debug, попередження в проді).
- Два застосунки з `own` на одне поле — відмова на `grunt app install` / `migrate`.
- `None` — значення, якого джерело не знає: не очищає поле й не створює різниці.

## 2. Передай значення — `grunt.sync_values`

```python
result = await grunt.sync_values(
    "Employee", card_name,
    {"idoc_login": login, "birth_date": born, "status": "Звільнений", "dismissal_date": None},
    source="idoc",                       # назва застосунку
    source_key=login,                    # стабільний ключ запису в джерелі
    notes={"status": "В айДок: «Звільнено»"},
    groups=[("status", "dismissal_date")],  # приймаються лише разом
)
# result.written / result.suggested / result.closed / result.error
```

- Запис — звичайне збереження (валідація, контролери, версії) від імені системи; у версії
  `DocVersion.source = "idoc"`, у хронології форми — «idoc».
- Документ не пройшов валідацію → пропускається, на ньому з'являється пояснення з помилкою;
  синхронізація йде далі.
- Повторний виклик без змін нічого не пише: ні версій, ні пропозицій.
- Значення збіглося з пропонованим → відкрита пропозиція стає `Outdated`.
- Відхилену пропозицію з тими самими значеннями не відкриваємо знову.

## 3. Те, що не є зміною поля

```python
await grunt.suggest_create("Employee", {"last_name": ..., "idoc_login": login},
                           source="idoc", source_key=f"new-{login}", note="Картки немає")
await grunt.suggest_note("Employee", card_name, source="idoc",
                         source_key=f"gone-{login}", note="Логіна немає в айДок")
await grunt.suggest_note("Department", None, source="idoc",
                         source_key=f"dep-{dep_id}", note="Відділ без відповідника")
```

## 4. Наприкінці повної синхронізації — `sweep_suggestions`

```python
await grunt.sweep_suggestions("idoc", seen_keys)  # ключі (source_key) цього прогону
```

Відкриті пропозиції джерела, ключів яких цього разу не було, стають `Outdated` — проблема зникла.

## Що бачить людина

- Панель «Пропозиції змін від …» над формою документа: старе → нове, «Прийняти», «Відхилити»,
  «Прийняти всі»; пояснення — «Зрозуміло»; група з невідомим значенням — «Заповнити у формі».
- Підказка під полем з відкритою пропозицією.
- Прийняття — збереження від імені користувача з його правами; у хронології «Іван Петренко, з idoc».
- Загальний список `ChangeSuggestion` (меню «Скрипти та інтеграції», System Manager) з масовими діями.

## Тести застосунку

Тестовий каркас (`grunt.testkit.make_app_fixtures`) вантажить hooks лише залежностей —
зареєструй `field_sources` свого застосунку в `conftest.py`:

```python
@pytest.fixture(autouse=True)
def _field_sources():
    from grunt.integrations.field_sources import register_field_sources
    from myapp.hooks import field_sources
    register_field_sources("myapp", field_sources)
```
