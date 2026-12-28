# CAPTCHA

Ядро знає **місця** (де питати) і робить перевірку; **провайдера** і налаштування дає
застосунок `captcha` (ALTCHA, Turnstile, hCaptcha). Сторінка чи метод ніколи не називає
провайдера: що показати й чи питати взагалі, вирішує сайт у **Налаштування → CAPTCHA**.

Без застосунку з CAPTCHA або без вибраного провайдера ніхто ні про що не питає — код
нижче працює й тоді, окремої гілки для цього не треба.

Готові місця ядра: `login`, `registration`, `password_recovery`, `email_code`. `cms` має
`web_form`, тож публічній WebForm достатньо поля «Вимагати CAPTCHA».

## Своє місце

`required_grunt = ">=0.32.2.dev20"` у `pyproject.toml`.

### 1. Оголоси його — `<app>/hooks.py`

```python
from grunt.captcha.base import Mode, Place

captcha_places = [
    Place("appeal", "Appeals", (Mode.NEVER, Mode.ALWAYS), Mode.ALWAYS),
]
```

`Place(name, label, modes, default)`: `modes` — що адміністратор може вибрати, `default` —
що діє, доки не вибрав. Рядок у налаштуваннях з'являється сам; `label` перекладається
через `.po` застосунку.

| Режим | Коли питає |
|-------|------------|
| `Mode.NEVER` | ніколи |
| `Mode.ALWAYS` | завжди |
| `Mode.AS_ASKED` | як каже сама форма — аргумент `wanted` |
| `Mode.AFTER_FAILURES` | після невдалих входів. Лише для входу з паролем: інших невдач ядро не рахує |

- Назва місця — одна на сайт: зайняту (зокрема `login`) перекрити не можна, діє перше оголошення.
- Місце є лише на сайтах, де застосунок встановлено; деінде `captcha_widget` і
  `require_captcha` дають `KeyError`.
- `pass_when_unavailable=True` (пропускати, поки провайдер лежить) — лише для входу, щоб не
  замкнути адміністратора. Публічній формі не став.

### 2. Сторінка з Jinja (`www/`)

```python
from typing import Any

lazy from grunt.captcha.service import TOKEN_FIELD, captcha_widget, require_captcha
lazy from grunt.errors import APIError


async def get_context(context: dict[str, Any]) -> dict[str, Any]:
    context["captcha"] = await captcha_widget("appeal")
    context.setdefault("values", {})
    return context


async def handle_post(context: dict[str, Any]) -> dict[str, Any]:
    request = context["request"]
    raw = await request.form()
    values = {k: v for k, v in raw.items() if k != TOKEN_FIELD}
    try:
        await require_captcha("appeal", request, token=str(raw.get(TOKEN_FIELD) or ""))
    except APIError as exc:
        return {"submit_error": str(exc.detail), "values": values}
    ...  # лише тепер зберігай файли й створюй документ
    return {"submitted": True}
```

```html
<form method="post">
  …
  {% if captcha %}<div class="field">{{ captcha_html(captcha) }}</div>{% endif %}
  <button type="submit">Надіслати</button>
</form>
```

- `captcha_html` — глобальна функція шаблонів: сама підключає скрипт, утримує форму до
  отримання токена й кладе його в поле `captcha_token`. Став її **всередину** `<form>`.
- Поверни введене назад: після відмови людина не має заповнювати форму знову.
- Для `Mode.AS_ASKED` передай `wanted=<прапорець форми>` в **обидва** виклики.

### 3. Метод API

```python
from grunt.api.context import whitelist
from starlette.requests import Request

lazy from grunt.captcha.service import require_captcha


@whitelist(method="POST", allow_guest=True)
async def subscribe(email: str, request: Request | None = None) -> None:
    await require_captcha("subscription", request)
    ...
```

- Токен береться із заголовка `X-Captcha-Token`; помилку не лови — клієнт отримає її код.
- Виклик із коду (`request is None`) проходить без перевірки.
- Що показати браузеру: `GET /api/v1/method/grunt.captcha.api.get_widget?place=subscription`
  → у `data` звичайного конверта `null` (питати не треба) або
  `{module, options, required, …}`.

| Код | HTTP | Значення |
|-----|------|----------|
| `CAPTCHA_REQUIRED` | 403 | токена немає |
| `CAPTCHA_FAILED` | 403 | провайдер відхилив токен |
| `CAPTCHA_UNAVAILABLE` | 503 | провайдер або налаштування не працюють |

Один токен — одна спроба: після будь-якої відповіді віджет треба скинути (`reset()`).

CAPTCHA не замінює обмеження частоти: ALTCHA не зупинить бота, який керує справжнім
браузером. Лишай `rate_limits` і добові ліміти.

## Свій провайдер

```python
# my_app/captcha.py
from typing import Any

from grunt.captcha.base import CaptchaProvider, Verdict


class MyCaptcha(CaptchaProvider):
    name = "my_captcha"
    label = "My CAPTCHA"
    needs = ("site_key", "secret_key")  # поля налаштувань, без яких не працює
    module = "/assets/my_app/my_captcha.js"
    origins = ("https://captcha.example.com",)  # звідки вантажиться скрипт — для CSP

    async def options(self, place: str) -> dict[str, Any]:
        return {"sitekey": self.settings["site_key"]}  # це бачить браузер

    async def verify(self, token: str, ip: str | None, place: str) -> Verdict:
        ...  # PASSED | REFUSED | UNAVAILABLE
```

```python
# my_app/hooks.py
captcha_providers = ["my_app.captcha.MyCaptcha"]
```

- `REFUSED` — лише коли винен токен. Мережа, 5xx, хибні ключі — `UNAVAILABLE`, із записом у
  лог: інакше збій виглядатиме як «ви робот».
- Секрет — ніколи в `options()` чи в лог.
- Став тайм-аут на HTTP-запит; довжину токена обмеж до перевірки.

Модуль для браузера (`public/my_captcha.js`):

```js
export async function mount(element, { sitekey, lang }) {
  // намалюй віджет в element
  return {
    async token() { return null },  // рядок або null, доки людина не пройшла перевірку
    reset() {},                     // токен використано
    destroy() {},
  }
}
```

Не зміг намалювати — кинь виняток: сторінка сама скаже, що перевірка не завантажилась.

## Тести

Провайдера підміни на рівні політики — мережа й застосунок `captcha` не потрібні:

```python
import pytest
from grunt.captcha.base import CaptchaPolicy, CaptchaProvider, Mode, Place, Rule, Verdict
from grunt.captcha.registry import captcha_registry


class Provider(CaptchaProvider):
    name = "fake"
    label = "Fake"
    module = "/assets/fake/fake.js"

    async def verify(self, token: str, ip: str | None, place: str) -> Verdict:
        return Verdict.PASSED if token == "good" else Verdict.REFUSED


class Policy(CaptchaPolicy):
    mode: Mode | None = None

    async def rule(self, place: Place) -> Rule | None:
        return Rule(self.mode or place.default, Provider())


@pytest.fixture
def captcha(monkeypatch) -> Policy:
    policy = Policy()
    # Місця враховуються лише для встановлених застосунків.
    monkeypatch.setattr(captcha_registry, "_apps", lambda: {"grunt", "my_app"})
    monkeypatch.setattr(captcha_registry, "policy", lambda: policy)
    return policy
```

Якщо тест не завантажує `hooks.py` застосунку, оголоси місця сам:
`captcha_registry.declare_place(place, "my_app")`.

Перевір: без токена, з поганим і з добрим; `Mode.NEVER`; сайт без CAPTCHA (`policy` → `None`).

## Якщо нікого не пускає

`grunt captcha disable --site <site>` вимикає CAPTCHA всюди, ключі лишаються. Без Redis
перезапусти сервер: працюючий процес пам'ятає старе до 5 хвилин.
