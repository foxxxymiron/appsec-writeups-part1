# AppSec Writeups & Labs — Часть 1: Теория и Основы

[English Version](README.md)

> **Статус: Завершено (Часть 1)**
> Этот репозиторий — Часть 1 моего пути в AppSec. Здесь собраны теоретические темы, базовые уязвимости и практические лаборатории (PortSwigger, Root-Me), выполненные на Этапах 1–21 моего роадмапа.
> 
> **📌 Теория и код:** Код уязвимого приложения и теоретическая база для этих лабораторий находятся в репозитории **[appsec-messenger-flask](https://github.com/foxxxymiron/appsec-messenger-flask)**.
>
> *Часть 2 (DAST, SCA, продвинутые инструменты) будет вестись в отдельном репозитории.*

Этот репозиторий содержит мои практические отчёты (writeups) и решения лабораторий по веб-безопасности, в основном с **PortSwigger Web Security Academy** и **Root-Me**.

Это часть моего самостоятельного учебного плана по AppSec. Цель репозитория — документировать прогресс, демонстрировать практические навыки поиска и эксплуатации веб-уязвимостей и служить личной базой знаний.

## 🎯 Прогресс роадмапа (Часть 1)

- [x] **Этап 1 и 2:** Основы Python и веб-приложений - *Завершено (см. локальное Flask-приложение)*
- [x] **Этап 3:** Клиентская часть (HTML + CSS + JS) - *Завершено в репозитории `appsec-messenger`*
- [x] **Этап 4:** Бэкенд Flask и аутентификация - *Завершено в репозитории `appsec-messenger-flask`*
- [x] **Этап 5:** База данных SQLite и CRUD - *Завершено*
- [x] **Этап 6:** SQL-инъекции (In-band / UNION) - *Завершено (см. папку `sql-injection/`)*
- [x] **Этап 7:** Слепые SQL-инъекции (Time, Boolean, Error) - *Завершено (см. папку `blind-sql-injection/`)*
- [x] **Этап 8:** Межсайтовый скриптинг (XSS) - Отражённый и Хранимый - *Завершено (см. папку `xss/`)*
- [x] **Этап 9:** DOM-based XSS - *Завершено (см. папку `dom-xss/`)*
- [x] **Этап 10:** Подделка межсайтовых запросов (CSRF) - *Завершено (см. папку `csrf/`)*
- [x] **Этап 11:** Подделка серверных запросов (SSRF) - *Завершено (см. папку `ssrf/`)*
- [x] **Этап 12:** Уязвимости бизнес-логики - *Завершено (см. папку `blv/`)*
- [x] **Этап 13:** Path Traversal (Обход путей) - *Завершено (см. папку `dt/`)*
- [x] **Этап 14:** Локальное включение файлов (LFI) - *Завершено (см. папку `lfi/`)*
- [x] **Этап 15:** Clickjacking (UI Redressing) - *Завершено (см. папку `clickjacking/`)*
- [x] **Этап 16:** XML External Entity (XXE) - *Завершено (см. папку `xxe/`)*
- [x] **Этап 17:** Состояние гонки (Race Condition) - *Завершено (см. папку `rc/`)*
- [x] **Этап 18:** Небезопасная прямая ссылка на объект (IDOR) - *Завершено (см. папку `idor/`)*
- [x] **Этап 19:** Аутентификация и безопасность API (обход 2FA) - *Завершено (см. папку `api-sec-auth/`)*
- [x] **Этап 20:** Безопасность API (BOLA/Rate Limiting) - *Завершено (см. папку `api-sec-auth/`)*
- [x] **Этап 21:** Автоматизация SQLmap (лаборатории PortSwigger) - *Завершено (см. папку `sqlmap-labs/`)*

*(Дальнейшие этапы — Docker, SAST, DAST, SCA — ведутся в основном репозитории `appsec-messenger-flask`).*

## 🛠 Продемонстрированные навыки

- **SQL-инъекции (SQLi):** UNION-атаки, обход аутентификации, эксфильтрация данных.
- **Слепые SQL-инъекции:** Time-based, Boolean-based и Error-based инференс. Автоматизация через Python-скрипты.
- **Автоматизация SQLmap:** Автоматический поиск и эксплуатация SQLi, включая обход WAF, error-based и слепые time-based техники.
- **Межсайтовый скриптинг (XSS):** Отражённый, Хранимый и DOM-based. Разрыв контекста, обход HTML-кодирования, jQuery-синки.
- **Подделка межсайтовых запросов (CSRF):** Обход отсутствующих защит, трюки с method override, уязвимости сессионных токенов, обход SameSite/Referer.
- **Подделка серверных запросов (SSRF):** Сканирование внутренних сетей, обход чёрных и белых списков, эксплуатация open redirect.
- **Уязвимости бизнес-логики:** Подмена цен, отрицательные количества, обход workflow, бесконечные деньги.
- **Path Traversal:** Обход фильтров через абсолютные пути, нерекурсивное удаление, URL-кодирование, проверка префикса, нулевые байты.
- **Локальное включение файлов (LFI):** Обход `open_basedir`, двойное URL-кодирование для обхода фильтров traversal, PHP-обёртки (`zip://`, `php://`, `data://`) для чтения произвольных файлов и выполнения кода через загрузку + включение.
- **XML External Entity (XXE):** Эксплуатация внешних сущностей для чтения локальных файлов (`/etc/passwd`), SSRF против внутренних сервисов (например, метаданные облака `169.254.169.254`), слепая OOB-эксфильтрация через вредоносные внешние DTD, обход ограничений DTD через `XInclude` в SVG. Защита через `defusedxml`, `lxml` (`resolve_entities=False`, `no_network=True`) и отключение Apache Batik `XInclude`.
- **Clickjacking (UI Redressing):** Обход CSRF-токенов через iframe-оверлеи, манипуляция предзаполненными формами, обход frame-buster скриптов (`sandbox`), цепочка clickjacking + DOM XSS, многошаговые атаки.
- **Состояние гонки (Race Condition):** Эксплуатация TOCTOU-уязвимостей в купонах, лимитах входа, single-endpoint и multi-endpoint workflow.
- **Небезопасная прямая ссылка на объект (IDOR):** Горизонтальная и вертикальная эскалация привилегий через контролируемые клиентом ID, role cookies, утечка данных через редирект, раскрытие пароля, обход контроля доступа на основе метода.
- **Обход аутентификации:** Брутфорс 2FA-кодов через обход механизма сброса сессии с помощью Python-скриптов и параллельного выполнения.
- **Безопасность API:** Обход rate limiting, BOLA (Broken Object Level Authorization).

## 📂 Структура репозитория

```text
appsec-writeups/
├── sql-injection/            # In-band SQLi отчёты
│   ├── screenshots/
│   └── 01-where-clause.md ...
├── blind-sql-injection/      # Слепые SQLi отчёты
│   ├── screenshots/
│   ├── scripts/              # Скрипты автоматизации
│   ├── 01-blind-time-retrieval.md
│   └── ...
├── sqlmap-labs/              # Автоматизация SQLmap (PortSwigger)
│   ├── screenshots/
│   ├── 01-oracle-version.md
│   ├── 02-postgresql-dump.md
│   ├── 03-blind-time-sqli.md
│   └── 04-listing-db-contents-oracle.md
├── xss/                      # XSS отчёты (Отражённый / Хранимый)
│   ├── screenshots/
│   ├── 01-reflected-xss.md
│   ├── 02-stored-xss.md
│   ├── 03-dom-xss.md
│   └── 04-attribute-xss.md
├── dom-xss/                  # DOM-based XSS отчёты
│   ├── screenshots/
│   ├── 01-dom-innerhtml.md
│   ├── 02-dom-jquery.md
│   ├── 03-dom-jquery-selector.md
│   └── 04-document-write-select.md
├── csrf/                     # CSRF отчёты
│   ├── screenshots/
│   ├── 01-csrf-no-defenses.md
│   ├── 02-csrf-method-override.md
│   ├── 03-csrf-token-session.md
│   ├── 04-csrf-samesite-lax.md
│   └── 05-csrf-referer-validation.md
├── ssrf/                     # SSRF отчёты
│   ├── screenshots/
│   ├── 01-basic-ssrf-local.md
│   ├── 02-basic-ssrf-backend.md
│   ├── 03-ssrf-blacklist.md
│   ├── 04-ssrf-open-redirect.md
│   └── 05-ssrf-whitelist.md
├── blv/                      # Уязвимости бизнес-логики
│   ├── screenshots/
│   ├── 01-excessive-trust.md
│   ├── 02-high-level-logic.md
│   ├── 03-workflow-validation.md
│   └── 04-infinite-money.md
├── dt/                       # Path Traversal отчёты
│   ├── screenshots/
│   ├── 01-simple-case.md
│   ├── 02-absolute-path.md
│   ├── 03-prefix-validation.md
│   ├── 04-non-recursive.md
│   ├── 05-url-decode.md
│   └── 06-null-byte.md
├── lfi/                      # LFI отчёты (Root-Me)
│   ├── screenshots/
│   ├── 01-lfi.md
│   ├── 01-lfi.ru.md
│   ├── 02-lfi-double-encoding.md
│   ├── 02-lfi-double-encoding.ru.md
│   ├── 03-lfi-wrappers.md
│   └── 03-lfi-wrappers.ru.md
├── clickjacking/             # Clickjacking отчёты (PortSwigger)
│   ├── screenshots/
│   ├── 01-basic-clickjacking-csrf.md
│   ├── 01-basic-clickjacking-csrf.ru.md
│   ├── 02-clickjacking-prefilled.md
│   ├── 02-clickjacking-prefilled.ru.md
│   ├── 03-clickjacking-frame-buster.md
│   ├── 03-clickjacking-frame-buster.ru.md
│   ├── 04-clickjacking-dom-xss.md
│   ├── 04-clickjacking-dom-xss.ru.md
│   ├── 05-multistep-clickjacking.md
│   └── 05-multistep-clickjacking.ru.md
├── xxe/                      # XXE отчёты (PortSwigger)
│   ├── screenshots/
│   ├── 01-xxe-external-entity.md
│   ├── 02-xxe-ssrf.md
│   ├── 03-xxe-blind-oob-dtd.md
│   └── 04-xxe-svg-xinclude.md
├── rc/                       # Race Condition отчёты (PortSwigger)
│   ├── screenshots/
│   ├── 01-limit-overrun.md
│   ├── 01-limit-overrun.ru.md
│   ├── 02-rate-limit-bypass.md
│   ├── 02-rate-limit-bypass.ru.md
│   ├── 03-single-endpoint.md
│   └── 04-multi-endpoint.md
├── idor/                     # IDOR отчёты (PortSwigger)
│   ├── screenshots/
│   ├── 01-role-cookie.md
│   ├── 01-role-cookie.ru.md
│   ├── 02-user-id-parameter.md
│   ├── 02-user-id-parameter.ru.md
│   ├── 03-user-id-guid.md
│   ├── 03-user-id-guid.ru.md
│   ├── 04-user-id-redirect-leak.md
│   ├── 04-user-id-redirect-leak.ru.md
│   ├── 05-user-id-password-disclosure.md
│   ├── 05-user-id-password-disclosure.ru.md
│   ├── 06-method-based-access-control.md
│   └── 06-method-based-access-control.ru.md
├── api-sec-auth/             # Уязвимости аутентификации (PortSwigger)
│   ├── screenshots/
│   ├── 01-username-enumeration.md
│   ├── 02-2fa-simple-bypass.md
│   ├── 03-bruteforce-ip-block.md
│   ├── 04-2fa-bruteforce.md
│   └── 04-2fa-bruteforce.ru.md
└── README.md
```

## 📝 Методология

Для каждой лаборатории отчёт следует стандартной структуре:

1. **Анализ уязвимости:** Понимание корневой причины и бэкенд-запроса.
2. **Шаги эксплуатации:** Точные пейлоады и логика их применения.
3. **Доказательства:** Скриншоты, подтверждающие успешную атаку (PoC).
4. **Защита (Mitigation):** Как уязвимость должна быть исправлена в исходном коде.

## 📚 Индекс лабораторий

### SQL-инъекции (In-band)
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | SQL-инъекция в WHERE (скрытые данные) | Apprentice | [Открыть отчёт](sql-injection/01-where-clause.md) |
| 02 | Обход входа | Apprentice | [Открыть отчёт](sql-injection/02-login-bypass.md) |
| 03 | Определение количества столбцов | Practitioner | [Открыть отчёт](sql-injection/03-union-columns.md) |
| 04 | Поиск столбца с текстом | Practitioner | [Открыть отчёт](sql-injection/04-union-find-text.md) |
| 05 | Извлечение данных из других таблиц | Practitioner | [Открыть отчёт](sql-injection/05-union-retrieve-data.md) |
| 06 | Извлечение нескольких значений в одном столбце | Practitioner | [Открыть отчёт](sql-injection/06-union-single-column.md) |

### Слепые SQL-инъекции (Inferential)
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | Временные задержки и извлечение информации | Practitioner | [Открыть отчёт](blind-sql-injection/01-blind-time-retrieval.md) |
| 02 | Условные ответы (Boolean-based) | Practitioner | [Открыть отчёт](blind-sql-injection/02-blind-boolean.md) |
| 03 | Условные ошибки (Error-based) | Practitioner | [Открыть отчёт](blind-sql-injection/03-blind-error.md) |
| 04 | Полный дамп БД (Автоматизация) | Custom | [Открыть отчёт](blind-sql-injection/04-full-db-dump.md) |
| 05 | Сравнение методов защиты | Theory | [Открыть отчёт](blind-sql-injection/05-protection-methods.md) |

### Автоматизация SQLmap (PortSwigger)
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | Запрос типа и версии БД на Oracle | Practitioner | [Открыть отчёт](sqlmap-labs/01-oracle-version.md) |
| 02 | Список содержимого БД на non-Oracle | Practitioner | [Открыть отчёт](sqlmap-labs/02-postgresql-dump.md) |
| 03 | Слепая SQL-инъекция с временными задержками | Practitioner | [Открыть отчёт](sqlmap-labs/03-blind-time-sqli.md) |
| 04 | Список содержимого БД на Oracle | Practitioner | [Открыть отчёт](sqlmap-labs/04-listing-db-contents-oracle.md) |

### Межсайтовый скриптинг (XSS)
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | Отражённый XSS в HTML-контексте | Apprentice | [Открыть отчёт](xss/01-reflected-xss.md) |
| 02 | Хранимый XSS в HTML-контексте | Apprentice | [Открыть отчёт](xss/02-stored-xss.md) |
| 03 | DOM XSS в sink document.write | Apprentice | [Открыть отчёт](xss/03-dom-xss.md) |
| 04 | Отражённый XSS в атрибуте | Practitioner | [Открыть отчёт](xss/04-attribute-xss.md) |

### DOM-based XSS
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | DOM XSS в innerHTML из location.search | Apprentice | [Открыть отчёт](dom-xss/01-dom-innerhtml.md) |
| 02 | DOM XSS в jQuery href из location.search | Apprentice | [Открыть отчёт](dom-xss/02-dom-jquery.md) |
| 03 | DOM XSS в jQuery selector через hashchange | Apprentice | [Открыть отчёт](dom-xss/03-dom-jquery-selector.md) |
| 04 | DOM XSS в document.write внутри select | Practitioner | [Открыть отчёт](dom-xss/04-document-write-select.md) |

### Подделка межсайтовых запросов (CSRF)
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | CSRF без защит | Apprentice | [Открыть отчёт](csrf/01-csrf-no-defenses.md) |
| 02 | CSRF с проверкой токена в зависимости от метода | Practitioner | [Открыть отчёт](csrf/02-csrf-method-override.md) |
| 03 | CSRF, где токен не привязан к сессии | Practitioner | [Открыть отчёт](csrf/03-csrf-token-session.md) |
| 04 | Обход SameSite Lax через method override | Practitioner | [Открыть отчёт](csrf/04-csrf-samesite-lax.md) |
| 05 | CSRF, где проверка Referer зависит от заголовка | Practitioner | [Открыть отчёт](csrf/05-csrf-referer-validation.md) |

### Подделка серверных запросов (SSRF)
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | Базовая SSRF против локального сервера | Apprentice | [Открыть отчёт](ssrf/01-basic-ssrf-local.md) |
| 02 | Базовая SSRF против бэкенд-системы | Apprentice | [Открыть отчёт](ssrf/02-basic-ssrf-backend.md) |
| 03 | SSRF с фильтром на основе чёрного списка | Practitioner | [Открыть отчёт](ssrf/03-ssrf-blacklist.md) |
| 04 | SSRF с обходом фильтра через open redirect | Practitioner | [Открыть отчёт](ssrf/04-ssrf-open-redirect.md) |
| 05 | SSRF с белым списком | Expert | [Открыть отчёт](ssrf/05-ssrf-whitelist.md) |

### Уязвимости бизнес-логики
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | Чрезмерное доверие клиентским контролам | Apprentice | [Открыть отчёт](blv/01-excessive-trust.md) |
| 02 | Уязвимость высокоуровневой логики | Apprentice | [Открыть отчёт](blv/02-high-level-logic.md) |
| 03 | Недостаточная валидация workflow | Practitioner | [Открыть отчёт](blv/03-workflow-validation.md) |
| 04 | Логическая ошибка бесконечных денег | Practitioner | [Открыть отчёт](blv/04-infinite-money.md) |

### Path Traversal
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | Path Traversal, простой случай | Apprentice | [Открыть отчёт](dt/01-simple-case.md) |
| 02 | Обход блокировки через абсолютный путь | Practitioner | [Открыть отчёт](dt/02-absolute-path.md) |
| 03 | Проверка начала пути | Practitioner | [Открыть отчёт](dt/03-prefix-validation.md) |
| 04 | Нерекурсивное удаление последовательностей | Practitioner | [Открыть отчёт](dt/04-non-recursive.md) |
| 05 | Удаление с избыточным URL-декодированием | Practitioner | [Открыть отчёт](dt/05-url-decode.md) |
| 06 | Проверка расширения с обходом через нулевой байт | Practitioner | [Открыть отчёт](dt/06-null-byte.md) |

### Локальное включение файлов (LFI) — Root-Me
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | LFI (обход open_basedir) | 30 баллов | [Открыть отчёт](lfi/01-lfi.md) |
| 02 | LFI - Двойное кодирование | 30 баллов | [Открыть отчёт](lfi/02-lfi-double-encoding.md) |
| 03 | LFI - Обёртки (zip://) | 40 баллов | [Открыть отчёт](lfi/03-lfi-wrappers.md) |

### XML External Entity (XXE) — PortSwigger
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | Эксплуатация XXE для чтения файлов | Apprentice | [Открыть отчёт](xxe/01-xxe-external-entity.md) |
| 02 | Эксплуатация XXE для SSRF-атак | Practitioner | [Открыть отчёт](xxe/02-xxe-ssrf.md) |
| 03 | Слепой XXE через OOB DTD | Practitioner | [Открыть отчёт](xxe/03-xxe-blind-oob-dtd.md) |
| 04 | XXE через SVG XInclude | Practitioner | [Открыть отчёт](xxe/04-xxe-svg-xinclude.md) |

### Clickjacking (UI Redressing) — PortSwigger
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | Базовый clickjacking с CSRF-токеном | Practitioner | [Открыть отчёт](clickjacking/01-basic-clickjacking-csrf.md) |
| 02 | Clickjacking с предзаполнением формы из URL | Practitioner | [Открыть отчёт](clickjacking/02-clickjacking-prefilled.md) |
| 03 | Clickjacking с frame buster скриптом | Practitioner | [Открыть отчёт](clickjacking/03-clickjacking-frame-buster.md) |
| 04 | Clickjacking для запуска DOM XSS | Practitioner | [Открыть отчёт](clickjacking/04-clickjacking-dom-xss.md) |
| 05 | Многошаговый clickjacking | Practitioner | [Открыть отчёт](clickjacking/05-multistep-clickjacking.md) |

### Состояние гонки (Race Condition) — PortSwigger
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | Переполнение лимита через гонку | Practitioner | [Открыть отчёт](rc/01-limit-overrun.md) |
| 02 | Обход rate limit через гонку | Practitioner | [Открыть отчёт](rc/02-rate-limit-bypass.md) |
| 03 | Single-endpoint гонки | Practitioner | [Открыть отчёт](rc/03-single-endpoint.md) |
| 04 | Multi-endpoint гонки | Practitioner | [Открыть отчёт](rc/04-multi-endpoint.md) |

### Небезопасная прямая ссылка на объект (IDOR) — PortSwigger
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | Роль пользователя контролируется параметром | Apprentice | [Открыть отчёт](idor/01-role-cookie.md) |
| 02 | ID пользователя контролируется параметром | Apprentice | [Открыть отчёт](idor/02-user-id-parameter.md) |
| 03 | ID пользователя с непредсказуемыми GUID | Apprentice | [Открыть отчёт](idor/03-user-id-guid.md) |
| 04 | Утечка данных через редирект | Apprentice | [Открыть отчёт](idor/04-user-id-redirect-leak.md) |
| 05 | Раскрытие пароля через параметр | Apprentice | [Открыть отчёт](idor/05-user-id-password-disclosure.md) |
| 06 | Обход контроля доступа на основе метода | Practitioner | [Открыть отчёт](idor/06-method-based-access-control.md) |

### Аутентификация — PortSwigger
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | Перечисление пользователей по разным ответам | Apprentice | [Открыть отчёт](api-sec-auth/01-username-enumeration.md) |
| 02 | Простой обход 2FA | Apprentice | [Открыть отчёт](api-sec-auth/02-2fa-simple-bypass.md) |
| 03 | Брутфорс stay-logged-in cookie | Practitioner | [Открыть отчёт](api-sec-auth/03-bruteforce-ip-block.md) |
| 04 | Обход 2FA через брутфорс | Expert | [Открыть отчёт](api-sec-auth/04-2fa-bruteforce.md) |

## 🚀 Планы на будущее (Часть 2)

Поскольку мой роадмап свернул в сторону **DevSecOps** (SAST, DAST, SCA), фокус моей практики сместился. Хотя решение лабораторий по веб-уязвимостям остается приоритетом, интегрировать их в ежедневный график обучения в том же объеме больше невозможно.

Было приятно работать над этим репозиторием, и я продолжу решать лаборатории и документировать их в **Части 2**. Ссылка на новый репозиторий будет добавлена здесь, как только он будет готов. Лаборатории будут решаться до тех пор, пока они не закончатся.

---

*Дисклеймер: Все атаки выполнялись на легальных, намеренно уязвимых средах, предоставленных PortSwigger Web Security Academy и Root-Me. Эти знания предназначены исключительно для образовательных и защитных целей.*