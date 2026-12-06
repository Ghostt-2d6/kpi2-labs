# Специфікація Lab 3: Sequence-діаграми для UC-06 (Оцінювання фільму)

## 1. Контекст і задача для AI

**Система:** Інформаційна система моніторингу користувацьких оцінок фільмів.
**Опори з попередніх робіт:** ER-модель із гілки `lab1` (`lab 1/er-model.md`, `lab 1/adr/001.md`: сутності `User`, `Movie`, `Rating`, `WatchStatus`) та Gherkin/EARS-сценарії прецеденту **UC-06** із гілки `lab2` (`lab 2/requirements.md`: `FR-01..FR-07`, `NFR-03`, `NFR-05`, `NFR-06`).
**Задача:** згенерувати **6 деталізованих sequence-діаграм** - по одній на кожен сценарій UC-06 (`1`, `2`, `3`, `4a`, `4b`, `4c`) - у форматі **Mermaid `sequenceDiagram`** та зберегти їх в одному файлі `lab 3/sequence-diagrams.md`.

## 2. Учасники взаємодії (Lifelines)

Використовувати лише фіксований пул учасників (1-в-1 до ER-моделі `lab1` та акторів `lab2`; не додавати `GenreRepository`, `PersonRepository`, `Database` або `TransactionManager`). На успішних діаграмах (`1`, `2`, `3`) задіяно 7 учасників (`Користувач` + 6 компонентів); на помилкових (`4a`, `4b`, `4c`) відображати **лише фактично задіяних** у сценарії учасників із `Note` про відсутність звернень до решти репозиторіїв:

- **Актори (з Lab 2):**
  - `Користувач` - авторизований користувач (сценарії `1`, `2`, `3`, `4a`, `4b`).
  - `Гість` - неавторизований відвідувач (сценарій `4c`).
- **Межа / клієнт:**
  - `WebUI` - інтерфейс картки фільму (`UC-03`/`UC-06`), приймає дію та відображає результат або помилку.
- **Прикладні сервіси:**
  - `RatingService` - точка входу UC-06, валідація `score` (ціле `1..10`), оркестрація бізнес-логіки, перерахунок `average_rating` (`HALF_UP`, 1 знак) та координація транзакції (`NFR-06`). У відповіді `RatingResult` обов'язково повертає `rated_at` (та `updated_at` за наявності `WatchStatus`) у форматі `ISO 8601 UTC` (`NFR-05`).
  - `AuthService` - перевірка сесії `User` (`verifySession(sessionToken) -->> userId`, де `userId` - `UUID` користувача з `username="olena"`, без підміни `User.id` на `User.username`; або `401 Unauthorized`).
- **Репозиторії сутностей (1-в-1 до ER-моделі Lab 1):**
  - `MovieRepository` (`Movie`) - перевірка існування `Movie.id`, оновлення `average_rating`.
  - `RatingRepository` (`Rating`) - пошук, створення та оновлення за природною унікальною парою `(userId, movieId)` **без сурогатного `ratingId`** (`lab 1/adr/001.md`), вибірка оцінок фільму для агрегації.
  - `WatchStatusRepository` (`WatchStatus`) - пошук статусу за `(userId, movieId)` **без сурогатного `id`**, оновлення `WATCH_LATER → WATCHED` із `updated_at` (`ISO 8601 UTC`).

**Позначення транзакції (`NFR-06`):** у сценаріях `1`, `2`, `3` перевірка `MovieRepository.findById(movieId)` і всі операції читання/запису оцінки, рейтингу та статусу виконуються **всередині** нативного блоку Mermaid `critical [Транзакція оцінювання (NFR-06)] ... end` (для усунення TOCTOU-гонитви з `FR-06`), який містить гілку `option [Помилка запису або конфлікт транзакції]` із відкатом (`rollback`).

## 3. Сценарії UC-06: кроки та комбіновані фрагменти

Усі три успішні сценарії (`1`, `2`, `3`) дотримуються **єдиного порядку кроків** методу `RatingService.submitRating()`.

### Сценарій 1 (Основний - перше оцінювання, `WatchStatus` відсутній)

- **Вхід і кроки:** `Користувач` (`username="olena"`) викликає `submitRating(movieId, score=9)` для `"Тіні забутих предків"` (`average_rating = null`) → `AuthService.verifySession(token) -->> userId (UUID, "olena")` → `RatingService.validateScore(9)` (OK) → у `critical`-транзакції: `MovieRepository.findById(movieId)` (знайдено) → `RatingRepository.findByUserAndMovie(userId, movieId)` (`null`) → `RatingRepository.create(userId, movieId, 9, ratedAtUtc)` → вибірка `[9]` і `recalculateAverageRating([9])` (`HALF_UP` → `9.0`) → `MovieRepository.updateAverageRating(movieId, 9.0)` → `WatchStatusRepository.findByUserAndMovie(userId, movieId)` (`null`) → повернення `RatingResult(score=9, rated_at=ISO 8601 UTC, average_rating=9.0, watchStatus=null)` у `WebUI`.
- **Фрагменти:** `critical` (з `option` rollback), `alt [Rating відсутній / Rating існує]` (гілка створення; в альтернативній - стислий `Note: див. Сценарій 2`) та `alt [WatchStatus == WATCH_LATER / відсутній або WATCHED]` (виконується `else` із `Note: WatchStatus залишається відсутнім`).

### Сценарій 2 (Альтернативний - повторне оцінювання, `WatchStatus = WATCHED`)

- **Вхід і кроки:** `Користувач` (`username="olena"`) викликає `submitRating(movieId, score=7)` для `"Тіні забутих предків"` (існує `Rating = 9`, інші оцінки `[8, 8]`, `WatchStatus = WATCHED`, `updated_at = "2026-12-01T12:00:00Z"`) → `verifySession(token) -->> userId (UUID, "olena")`, `validateScore(7)` → у `critical`-транзакції: `MovieRepository.findById(movieId)` → `RatingRepository.findByUserAndMovie(userId, movieId)` (знайдено) → `RatingRepository.update(userId, movieId, 7, ratedAtUtc)` (без дубліката) → вибірка `[7, 8, 8]` і `HALF_UP` → `7.7` → `MovieRepository.updateAverageRating(movieId, 7.7)` → `WatchStatusRepository.findByUserAndMovie(userId, movieId)` (`WATCHED`) → повернення `RatingResult(score=7, rated_at=ISO 8601 UTC, average_rating=7.7, watchStatus=WATCHED, updated_at="2026-12-01T12:00:00Z")` у `WebUI`.
- **Фрагменти:** `critical` (з `option` rollback), `alt [Rating існує / Rating відсутній]` (гілка оновлення) та `alt [WatchStatus == WATCH_LATER / WATCHED або відсутній]` (гілка `else` із `Note: статус WATCHED та updated_at не змінюються`).

### Сценарій 3 (Граничний - автооновлення `WATCH_LATER → WATCHED`)

- **Вхід і кроки:** `Користувач` (`username="olena"`) викликає `submitRating(movieId, score=8)` для `"Земля"` (`average_rating = null`, `WatchStatus = WATCH_LATER`, `updated_at = "2026-12-01T10:00:00Z"`) → `verifySession(token) -->> userId (UUID, "olena")`, `validateScore(8)` → у `critical`-транзакції: `MovieRepository.findById(movieId)` → `RatingRepository.findByUserAndMovie(userId, movieId)` (`null`) → `alt` (створення `Rating(score=8, ratedAtUtc)`) → паралельне читання `RatingRepository.findScoresByMovie(movieId)` (`[8]`) та `WatchStatusRepository.findByUserAndMovie(userId, movieId)` (`WATCH_LATER`) → `recalculateAverageRating([8])` (`HALF_UP` → `8.0`) → `MovieRepository.updateAverageRating(movieId, 8.0)` → `opt [WatchStatus.status == WATCH_LATER]`: `WatchStatusRepository.updateStatus(userId, movieId, WATCHED, updatedAtUtc)` → повернення `RatingResult(score=8, rated_at=ISO 8601 UTC, average_rating=8.0, watchStatus=WATCHED, updated_at=ISO 8601 UTC)` у `WebUI`.
- **Фрагменти:** `critical` (з `option` rollback), `alt [Rating відсутній / Rating існує]`, `par [Вибірка оцінок фільму] ... and [Перевірка WatchStatus] ... end` та `opt [WatchStatus.status == WATCH_LATER]`.

### Сценарій 4a (Помилковий - невалідна оцінка: `0`, `11`, `7.5`)

- **Учасники:** `Користувач`, `WebUI`, `RatingService`, `AuthService`.
- **Вхід і кроки:** `Користувач` (`username="olena"`) передає невалідне значення `score` (`0`, `11`, `7.5`) для `"Тіні забутих предків"` (`average_rating = 8.3`) → `AuthService.verifySession(token) -->> userId (UUID, "olena")` → `RatingService.validateScore(score)` відхиляє значення **до** звернень до репозиторіїв → повернення `"Оцінка має бути цілим числом від 1 до 10"` у `WebUI`.
- **Фрагменти:** `loop [для кожного значення: 0, 11, 7.5]` та вкладений `alt [score неціле або поза 1..10 / валідне]` (в успішній гілці - стислий `Note: продовження основного потоку (див. Сценарії 1–3)`).

### Сценарій 4b (Помилковий - неіснуючий або видалений `Movie.id`)

- **Учасники:** `Користувач`, `WebUI`, `RatingService`, `AuthService`, `MovieRepository`.
- **Вхід і кроки:** `Користувач` (`username="olena"`) викликає `submitRating("m-deleted", 8)` → `verifySession(token) -->> userId (UUID, "olena")` → `validateScore(8)` (OK) → `MovieRepository.findById("m-deleted")` повертає `null` → переривання операції без звернень до `RatingRepository` і `WatchStatusRepository` → повернення `"Фільм із зазначеним ідентифікатором не знайдено"` у `WebUI`.
- **Фрагменти:** `alt [Movie не знайдено / Movie знайдено]` (гілка помилки; в успішній - стислий `Note: див. Сценарії 1–3`).

### Сценарій 4c (Помилковий - неавторизований `Гість`)

- **Учасники:** `Гість`, `WebUI`, `RatingService`, `AuthService`.
- **Вхід і кроки:** `Гість` викликає `submitRating(movieId, 8)` для `"Тіні забутих предків"` → `AuthService.verifySession(token)` повертає `401 Unauthorized` → негайне відхилення без звернень до репозиторіїв → `WebUI` відображає `"Оцінювання доступне лише авторизованим користувачам"` і пропонує вхід (`UC-05`).
- **Фрагменти:** `alt [сесія відсутня або невалідна / сесія валідна]` (гілка `401 Unauthorized`; в успішній - стислий `Note: див. Сценарії 1–3`).

## 4. Поза обсягом (Out of Scope)

- Сценарії інших прецедентів (`UC-01..UC-05`, `UC-07`, `UC-08`) та внутрішні кроки завантаження картки фільму (`UC-03` розглядається як передумова).
- Деталі мережевої та інфраструктурної взаємодії (DNS, TLS handshake, балансувальники, кеш Redis, черги повідомлень).
- Конкретні SQL-запити, вибір фреймворку, бібліотек чи реалізація коду.

## 5. Критерії прийняття (Acceptance Criteria)

1. У `lab 3/sequence-diagrams.md` створено рівно **6 окремих sequence-діаграм** - по одній на кожен сценарій UC-06 із Lab 2 (`1`, `2`, `3`, `4a`, `4b`, `4c`), із точним збереженням тестових даних і текстів повідомлень про помилки.
2. Усі учасники належать до фіксованого пулу з розділу 2 й узгоджені з ER-моделлю Lab 1 (`User`, `Movie`, `Rating`, `WatchStatus`) та акторами Lab 2 (`Користувач`, `Гість`); зайві сутності/сервіси й порожні lifelines на помилкових діаграмах відсутні.
3. Усі виклики мають реалістичні програмні назви (`submitRating(...)`, `verifySession(...)`, `validateScore(...)`, `recalculateAverageRating(...)` тощо), не використовують сурогатних `ratingId`/`watchStatusId`, чітко розрізняють `User.id` (`UUID`) та `User.username`, а кожен синхронний виклик має явне `return`-повідомлення.
4. Кожна діаграма містить щонайменше один комбінований фрагмент (`alt`, `opt`, `loop` або `par`); на наборі представлені всі чотири типи (`alt`, `opt`, `loop`, `par`), а транзакція (`NFR-06`) у сценаріях `1`–`3` оформлена через `critical` (із `MovieRepository.findById` усередині та гілкою `option` для `rollback`).
5. Activation bars коректні: активація учасника, який працює до/після умовного фрагмента або в кількох гілках, відкривається до фрагмента і закривається після нього (не обривається всередині гілок `alt`/`opt`/`critical`).
6. Дотримано бізнес-інваріанти Lab 1 / Lab 2: `score` - ціле `1..10`, унікальність `(User, Movie)`, округлення `average_rating` за `HALF_UP` до 1 знака після коми, часові мітки (`rated_at`, `updated_at`) в `ISO 8601 UTC` зберігаються і повертаються у `RatingResult` (`NFR-05`), нестворення `WatchStatus` за його відсутності, незмінність `updated_at` при `WATCHED`.
7. Усі 6 діаграм читабельні, не перевантажені та рендеряться чисто на GitHub; довгі `Note` та підписи стрілок (понад ~65 символів) розбито перенесенням `<br/>` без розтягування колонок.
