# AppSec Writeups & Labs

[English Version](README.md)

Этот репозиторий содержит мои практические отчеты (writeups) и решения лабораторных работ по веб-безопасности, в основном с **PortSwigger Web Security Academy** и **Root-Me**.

Это часть моего самостоятельного плана обучения AppSec. Цель репозитория — документировать прогресс, демонстрировать практические навыки поиска и эксплуатации уязвимостей, а также служить личной базой знаний.

## 🎯 Прогресс по плану

- [x] **Этап 1 и 2:** Основы Python и веб-приложений - *Завершено (см. локальное Flask-приложение)*
- [x] **Этап 3:** Клиентская часть (HTML + CSS + JS) - *Завершено в репозитории `appsec-messenger`*
- [x] **Этап 4:** Бэкенд на Flask и аутентификация - *Завершено в репозитории `appsec-messenger-flask`*
- [x] **Этап 5:** База данных SQLite и CRUD - *Завершено*
- [x] **Этап 6:** SQL-инъекции (In-band / UNION) - *Завершено (см. папку `sql-injection/`)*
- [x] **Этап 7:** Слепые SQL-инъекции (Time, Boolean, Error) - *Завершено (см. папку `blind-sql-injection/`)*
- [x] **Этап 8:** Межсайтовый скриптинг (XSS) - Reflected и Stored - *Завершено (см. папку `xss/`)*
- [x] **Этап 9:** DOM-based XSS - *Завершено (см. папку `dom-xss/`)*
- [x] **Этап 10:** Подделка межсайтовых запросов (CSRF) - *Завершено (см. папку `csrf/`)*
- [x] **Этап 11:** Подделка запросов на стороне сервера (SSRF) - *Завершено (см. папку `ssrf/`)*
- [x] **Этап 12:** Уязвимости бизнес-логики - *Завершено (см. папку `blv/`)*
- [x] **Этап 13:** Обход каталогов (Path Traversal) - *Завершено (см. папку `dt/`)*
- [x] **Этап 14:** Включение локальных файлов (LFI) - *Завершено (см. папку `lfi/`)*
- [x] **Этап 15:** Кликджекинг (UI Redressing) - *Завершено (см. папку `clickjacking/`)*
- [x] **Этап 16:** Внешние сущности XML (XXE) - *Завершено (см. папку `xxe/`)*
- [x] **Этап 17:** Состояние гонки (Race Condition) - *Завершено (см. папку `rc/`)*
- [x] **Этап 18:** Небезопасная прямая ссылка на объект (IDOR) - *Завершено (см. папку `idor/`)*
- [x] **Этап 19:** Аутентификация и безопасность API (обход 2FA) - *Завершено (см. папку `api-sec-auth/`)*
- [x] **Этап 21:** Автоматизация SQLmap (лаборатории PortSwigger) - *Завершено (см. папку `sqlmap-labs/`)*
- [ ] **Этап 22:** Автоматизация XSStrike - *В процессе*

## 🛠 Продемонстрированные навыки

- **SQL-инъекции (SQLi):** UNION-атаки, обход аутентификации, извлечение данных.
- **Слепые SQL-инъекции:** Инференция на основе времени, логики и ошибок. Автоматизация через Python-скрипты.
- **Автоматизация SQLmap:** Автоматический поиск и эксплуатация SQLi, включая обход WAF, error-based и blind time-based техники.
- **Межсайтовый скриптинг (XSS):** Reflected, Stored и DOM-based. Разрыв контекста, обход HTML-кодирования, jQuery-синки.
- **Подделка межсайтовых запросов (CSRF):** Обход отсутствующих защит, трюки с method override, уязвимости сессионных токенов, обход SameSite/Referer.
- **Подделка запросов на стороне сервера (SSRF):** Сканирование внутренних сетей, обход черных и белых списков, эксплуатация открытых редиректов.
- **Уязвимости бизнес-логики:** Подмена цен, отрицательные количества, обход workflow, бесконечные деньги.
- **Обход каталогов (Path Traversal):** Обход фильтров через абсолютные пути, нерекурсивную очистку, URL-кодирование, валидацию префикса и нулевые байты.
- **Включение локальных файлов (LFI):** Обход ограничений `open_basedir`, двойное URL-кодирование для обхода фильтров, PHP-обертки (`zip://`, `php://`, `data://`) для чтения файлов и выполнения кода через загрузку + включение.
- **Внешние сущности XML (XXE):** Чтение локальных файлов (`/etc/passwd`), SSRF против внутренних сервисов (метаданные облака `169.254.169.254`), слепая OOB-эксфильтрация через внешние DTD, обход ограничений с помощью `XInclude` в SVG. Митигация через `defusedxml`, `lxml` (`resolve_entities=False`, `no_network=True`) и отключение Apache Batik `XInclude`.
- **Кликджекинг:** Обход CSRF-токенов через iframe-оверлеи, предзаполнение форм, обход frame-buster скриптов (`sandbox`), цепочка с DOM-based XSS, многошаговые атаки.
- **Состояние гонки (Race Condition):** Эксплуатация TOCTOU-уязвимостей в купонах, лимитах логина, single-endpoint и multi-endpoint сценариях.
- **Небезопасная прямая ссылка на объект (IDOR):** Горизонтальное и вертикальное повышение привилегий через контролируемые клиентом ID, ролевые куки, утечки в редиректах, раскрытие паролей, обход контроля доступа на основе методов.
- **Обход аутентификации:** Брутфорс 2FA-кодов через обход механизмов сброса сессии с помощью Python-скриптов и параллельного выполнения.
- *В планах: XSStrike, загрузка файлов, управление секретами, CORS, JWT, SAST/DAST.*

## 📂 Структура репозитория

```text
appsec-writeups/
├── sql-injection/            # Отчеты по In-band SQLi
│   ├── screenshots/
│   └── 01-where-clause.md ...
├── blind-sql-injection/      # Отчеты по слепым SQLi
│   ├── screenshots/
│   ├── scripts/              # Скрипты автоматизации
│   ├── 01-blind-time-retrieval.md
│   └── ...
├── sqlmap-labs/              # Отчеты по автоматизации SQLmap (PortSwigger)
│   ├── screenshots/
│   ├── 01-oracle-version.md
│   ├── 02-postgresql-dump.md
│   ├── 03-blind-time-sqli.md
│   └── 04-listing-db-contents-oracle.md
├── xss/                      # Отчеты по XSS (Reflected / Stored)
│   ├── screenshots/
│   ├── 01-reflected-xss.md
│   ├── 02-stored-xss.md
│   ├── 03-dom-xss.md
│   └── 04-attribute-xss.md
├── dom-xss/                  # Отчеты по DOM-based XSS
│   ├── screenshots/
│   ├── 01-dom-innerhtml.md
│   ├── 02-dom-jquery.md
│   ├── 03-dom-jquery-selector.md
│   └── 04-document-write-select.md
├── csrf/                     # Отчеты по CSRF
│   ├── screenshots/
│   ├── 01-csrf-no-defenses.md
│   ├── 02-csrf-method-override.md
│   ├── 03-csrf-token-session.md
│   ├── 04-csrf-samesite-lax.md
│   └── 05-csrf-referer-validation.md
├── ssrf/                     # Отчеты по SSRF
│   ├── screenshots/
│   ├── 01-basic-ssrf-local.md
│   ├── 02-basic-ssrf-backend.md
│   ├── 03-ssrf-blacklist.md
│   ├── 04-ssrf-open-redirect.md
│   └── 05-ssrf-whitelist.md
├── blv/                      # Отчеты по уязвимостям бизнес-логики
│   ├── screenshots/
│   ├── 01-excessive-trust.md
│   ├── 02-high-level-logic.md
│   ├── 03-workflow-validation.md
│   └── 04-infinite-money.md
├── dt/                       # Отчеты по Path Traversal
│   ├── screenshots/
│   ├── 01-simple-case.md
│   ├── 02-absolute-path.md
│   ├── 03-prefix-validation.md
│   ├── 04-non-recursive.md
│   ├── 05-url-decode.md
│   └── 06-null-byte.md
├── lfi/                      # Отчеты по LFI (Root-Me)
│   ├── screenshots/
│   ├── 01-lfi.md
│   ├── 01-lfi.ru.md
│   ├── 02-lfi-double-encoding.md
│   ├── 02-lfi-double-encoding.ru.md
│   ├── 03-lfi-wrappers.md
│   └── 03-lfi-wrappers.ru.md
├── clickjacking/             # Отчеты по кликджекингу (PortSwigger)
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
├── xxe/                      # Отчеты по XXE (PortSwigger)
│   ├── screenshots/
│   ├── 01-xxe-external-entity.md
│   ├── 02-xxe-ssrf.md
│   ├── 03-xxe-blind-oob-dtd.md
│   └── 04-xxe-svg-xinclude.md
├── rc/                       # Отчеты по Race Condition (PortSwigger)
│   ├── screenshots/
│   ├── 01-limit-overrun.md
│   ├── 01-limit-overrun.ru.md
│   ├── 02-rate-limit-bypass.md
│   ├── 02-rate-limit-bypass.ru.md
│   ├── 03-single-endpoint.md
│   └── 04-multi-endpoint.md
├── idor/                     # Отчеты по IDOR (PortSwigger)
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
├── api-sec-auth/             # Отчеты по уязвимостям аутентификации (PortSwigger)
│   ├── screenshots/
│   ├── 01-username-enumeration.md
│   ├── 02-2fa-simple-bypass.md
│   ├── 03-bruteforce-ip-block.md
│   └── 04-2fa-bruteforce.md
│   └── 04-2fa-bruteforce.ru.md
└── README.md
```

## 📝 Методология

Для каждой лабораторной работы отчет следует стандартной структуре:

1. **Анализ уязвимости:** Понимание первопричины и бэкенд-запроса.
2. **Шаги эксплуатации:** Точные использованные payload'ы и логика их применения.
3. **Доказательства:** Скриншоты PoC, демонстрирующие успешную атаку.
4. **Меры противодействия:** Как уязвимость должна быть исправлена в исходном коде.

## 📚 Индекс лабораторий

### SQL-инъекции (In-band)
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | SQL-инъекция в WHERE (скрытые данные) | Apprentice | [Открыть отчет](sql-injection/01-where-clause.md) |
| 02 | Обход логина | Apprentice | [Открыть отчет](sql-injection/02-login-bypass.md) |
| 03 | Определение количества колонок | Practitioner | [Открыть отчет](sql-injection/03-union-columns.md) |
| 04 | Поиск колонки с текстом | Practitioner | [Открыть отчет](sql-injection/04-union-find-text.md) |
| 05 | Извлечение данных из других таблиц | Practitioner | [Открыть отчет](sql-injection/05-union-retrieve-data.md) |
| 06 | Извлечение нескольких значений в одной колонке | Practitioner | [Открыть отчет](sql-injection/06-union-single-column.md) |

### Слепые SQL-инъекции (Inferential)
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | Временные задержки и извлечение информации | Practitioner | [Открыть отчет](blind-sql-injection/01-blind-time-retrieval.md) |
| 02 | Условные ответы (Boolean-based) | Practitioner | [Открыть отчет](blind-sql-injection/02-blind-boolean.md) |
| 03 | Условные ошибки (Error-based) | Practitioner | [Открыть отчет](blind-sql-injection/03-blind-error.md) |
| 04 | Полный дамп базы данных (автоматизация) | Custom | [Открыть отчет](blind-sql-injection/04-full-db-dump.md) |
| 05 | Сравнение методов защиты | Theory | [Открыть отчет](blind-sql-injection/05-protection-methods.md) |

### Автоматизация SQLmap (PortSwigger)
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | Определение типа и версии БД на Oracle | Practitioner | [Открыть отчет](sqlmap-labs/01-oracle-version.md) |
| 02 | Перечисление содержимого БД на не-Oracle | Practitioner | [Открыть отчет](sqlmap-labs/02-postgresql-dump.md) |
| 03 | Слепая SQL-инъекция с временными задержками | Practitioner | [Открыть отчет](sqlmap-labs/03-blind-time-sqli.md) |
| 04 | Перечисление содержимого БД на Oracle | Practitioner | [Открыть отчет](sqlmap-labs/04-listing-db-contents-oracle.md) |

### Межсайтовый скриптинг (XSS)
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | Reflected XSS в HTML-контексте | Apprentice | [Открыть отчет](xss/01-reflected-xss.md) |
| 02 | Stored XSS в HTML-контексте | Apprentice | [Открыть отчет](xss/02-stored-xss.md) |
| 03 | DOM XSS в document.write | Apprentice | [Открыть отчет](xss/03-dom-xss.md) |
| 04 | Reflected XSS в атрибуте | Practitioner | [Открыть отчет](xss/04-attribute-xss.md) |

### DOM-based XSS
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | DOM XSS в innerHTML (location.search) | Apprentice | [Открыть отчет](dom-xss/01-dom-innerhtml.md) |
| 02 | DOM XSS в jQuery href (location.search) | Apprentice | [Открыть отчет](dom-xss/02-dom-jquery.md) |
| 03 | DOM XSS в jQuery-селекторе (hashchange) | Apprentice | [Открыть отчет](dom-xss/03-dom-jquery-selector.md) |
| 04 | DOM XSS в document.write внутри select | Practitioner | [Открыть отчет](dom-xss/04-document-write-select.md) |

### Подделка межсайтовых запросов (CSRF)
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | CSRF без защиты | Apprentice | [Открыть отчет](csrf/01-csrf-no-defenses.md) |
| 02 | CSRF с обходом валидации токена через метод | Practitioner | [Открыть отчет](csrf/02-csrf-method-override.md) |
| 03 | CSRF с токеном, не привязанным к сессии | Practitioner | [Открыть отчет](csrf/03-csrf-token-session.md) |
| 04 | Обход SameSite Lax через method override | Practitioner | [Открыть отчет](csrf/04-csrf-samesite-lax.md) |
| 05 | CSRF с валидацией Referer | Practitioner | [Открыть отчет](csrf/05-csrf-referer-validation.md) |

### Подделка запросов на стороне сервера (SSRF)
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | Базовая SSRF против локального сервера | Apprentice | [Открыть отчет](ssrf/01-basic-ssrf-local.md) |
| 02 | Базовая SSRF против бэкенда | Apprentice | [Открыть отчет](ssrf/02-basic-ssrf-backend.md) |
| 03 | SSRF с черным списком | Practitioner | [Открыть отчет](ssrf/03-ssrf-blacklist.md) |
| 04 | SSRF с обходом через открытый редирект | Practitioner | [Открыть отчет](ssrf/04-ssrf-open-redirect.md) |
| 05 | SSRF с белым списком | Expert | [Открыть отчет](ssrf/05-ssrf-whitelist.md) |

### Уязвимости бизнес-логики
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | Чрезмерное доверие клиентским данным | Apprentice | [Открыть отчет](blv/01-excessive-trust.md) |
| 02 | Логическая уязвимость высокого уровня | Apprentice | [Открыть отчет](blv/02-high-level-logic.md) |
| 03 | Недостаточная валидация workflow | Practitioner | [Открыть отчет](blv/03-workflow-validation.md) |
| 04 | Бесконечные деньги | Practitioner | [Открыть отчет](blv/04-infinite-money.md) |

### Path Traversal
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | Простой обход каталога | Apprentice | [Открыть отчет](dt/01-simple-case.md) |
| 02 | Обход через абсолютный путь | Practitioner | [Открыть отчет](dt/02-absolute-path.md) |
| 03 | Валидация начала пути | Practitioner | [Открыть отчет](dt/03-prefix-validation.md) |
| 04 | Нерекурсивная очистка | Practitioner | [Открыть отчет](dt/04-non-recursive.md) |
| 05 | Обход через URL-декодирование | Practitioner | [Открыть отчет](dt/05-url-decode.md) |
| 06 | Обход через нулевой байт | Practitioner | [Открыть отчет](dt/06-null-byte.md) |

### Включение локальных файлов (LFI) — Root-Me
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | LFI (обход open_basedir) | 30 pts | [Открыть отчет](lfi/01-lfi.md) |
| 02 | LFI — двойное кодирование | 30 pts | [Открыть отчет](lfi/02-lfi-double-encoding.md) |
| 03 | LFI — обертки (zip://) | 40 pts | [Открыть отчет](lfi/03-lfi-wrappers.md) |

### Внешние сущности XML (XXE) — PortSwigger
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | Извлечение файлов через XXE | Apprentice | [Открыть отчет](xxe/01-xxe-external-entity.md) |
| 02 | XXE для SSRF-атак | Practitioner | [Открыть отчет](xxe/02-xxe-ssrf.md) |
| 03 | Слепой XXE через OOB DTD | Practitioner | [Открыть отчет](xxe/03-xxe-blind-oob-dtd.md) |
| 04 | XXE через SVG XInclude | Practitioner | [Открыть отчет](xxe/04-xxe-svg-xinclude.md) |

### Кликджекинг (UI Redressing) — PortSwigger
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | Базовый кликджекинг с CSRF-токеном | Practitioner | [Открыть отчет](clickjacking/01-basic-clickjacking-csrf.md) |
| 02 | Кликджекинг с предзаполнением формы | Practitioner | [Открыть отчет](clickjacking/02-clickjacking-prefilled.md) |
| 03 | Кликджекинг с frame buster | Practitioner | [Открыть отчет](clickjacking/03-clickjacking-frame-buster.md) |
| 04 | Кликджекинг для запуска DOM-based XSS | Practitioner | [Открыть отчет](clickjacking/04-clickjacking-dom-xss.md) |
| 05 | Многошаговый кликджекинг | Practitioner | [Открыть отчет](clickjacking/05-multistep-clickjacking.md) |

### Состояние гонки (Race Condition) — PortSwigger
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | Превышение лимита через race condition | Practitioner | [Открыть отчет](rc/01-limit-overrun.md) |
| 02 | Обход rate limit через race condition | Practitioner | [Открыть отчет](rc/02-rate-limit-bypass.md) |
| 03 | Single-endpoint race condition | Practitioner | [Открыть отчет](rc/03-single-endpoint.md) |
| 04 | Multi-endpoint race condition | Practitioner | [Открыть отчет](rc/04-multi-endpoint.md) |

### Небезопасная прямая ссылка на объект (IDOR) — PortSwigger
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | Роль пользователя через параметр запроса | Apprentice | [Открыть отчет](idor/01-role-cookie.md) |
| 02 | ID пользователя через параметр запроса | Apprentice | [Открыть отчет](idor/02-user-id-parameter.md) |
| 03 | ID пользователя с непредсказуемыми GUID | Apprentice | [Открыть отчет](idor/03-user-id-guid.md) |
| 04 | Утечка данных в редиректе | Apprentice | [Открыть отчет](idor/04-user-id-redirect-leak.md) |
| 05 | Раскрытие пароля через ID | Apprentice | [Открыть отчет](idor/05-user-id-password-disclosure.md) |
| 06 | Обход контроля доступа на основе методов | Practitioner | [Открыть отчет](idor/06-method-based-access-control.md) |

### Аутентификация — PortSwigger
| # | Название лаборатории | Сложность | Ссылка |
|---|---|---|---|
| 01 | Перечисление пользователей по разным ответам | Apprentice | [Открыть отчет](api-sec-auth/01-username-enumeration.md) |
| 02 | Простой обход 2FA | Apprentice | [Открыть отчет](api-sec-auth/02-2fa-simple-bypass.md) |
| 03 | Брутфорс куки stay-logged-in | Practitioner | [Открыть отчет](api-sec-auth/03-bruteforce-ip-block.md) |
| 04 | Обход 2FA через брутфорс | Expert | [Открыть отчет](api-sec-auth/04-2fa-bruteforce.md) |

---

*Отказ от ответственности: Все атаки проводились на легальных, намеренно уязвимых средах, предоставленных PortSwigger Web Security Academy и Root-Me. Эти знания предназначены исключительно для образовательных и защитных целей.*