# Специфікація Lab 3: Sequence-діаграми для UC-06 (Оцінювання фільму)

## 1. Контекст і задача для AI

**Система:** вебсистема каталогу та оцінювання фільмів.
**Опори з попередніх робіт:** ER-модель із гілки `lab1` (`lab 1/er-model.md`, `lab 1/adr/001.md`: сутності `User`, `Movie`, `Rating`, `WatchStatus`) та Gherkin/EARS-сценарії прецеденту **UC-06** із гілки `lab2` (`lab 2/requirements.md`: `FR-01..FR-07`, `NFR-03`, `NFR-05`, `NFR-06`).
**Задача:** згенерувати **6 деталізованих sequence-діаграм** - по одній на кожен сценарій UC-06 (`1`, `2`, `3`, `4a`, `4b`, `4c`) - у форматі **Mermaid `sequenceDiagram`** та зберегти їх в одному файлі `lab 3/sequence-diagrams.md`.

## 2. Учасники взаємодії (Lifelines)

Використовувати лише фіксований пул учасників (1-в-1 до ER-моделі `lab1` та акторів `lab2`; не додавати `GenreRepository`, `PersonRepository`, `Database` або `TransactionManager`). На успішних діаграмах (`1`, `2`, `3`) задіяно всіх 7 учасників; на помилкових (`4a`, `4b`, `4c`) відображати **лише фактично задіяних** у сценарії учасників із `Note` про відсутність звернень до решти репозиторіїв:

- **Актори (з Lab 2):**
  - `Користувач` - авторизований користувач (сценарії `1`, `2`, `3`, `4a`, `4b`).
  - `Гість` - неавторизований відвідувач (сценарій `4c`).
- **Межа / клієнт:**
  - `WebUI` - інтерфейс картки фільму (`UC-03`/`UC-06`), приймає дію та відображає результат або помилку.
- **Прикладні сервіси:**
  - `RatingService` - точка входу UC-06, валідація `score` (ціле `1..10`), оркестрація бізнес-логіки, перерахунок `average_rating` (`HALF_UP`, 1 знак) та координація транзакції (`NFR-06`).
  - `AuthService` - перевірка сесії `User` (`verifySession(sessionToken) -->> userId` або `401 Unauthorized`).
- **Репозиторії сутностей (1-в-1 до ER-моделі Lab 1):**
  - `MovieRepository` (`Movie`) - перевірка існування `Movie.id`, оновлення `average_rating`.
  - `RatingRepository` (`Rating`) - пошук, створення та оновлення за природною унікальною парою `(userId, movieId)` **без сурогатного `ratingId`** (`lab 1/adr/001.md`), вибірка оцінок фільму для агрегації.
  - `WatchStatusRepository` (`WatchStatus`) - пошук статусу за `(userId, movieId)` **без сурогатного `id`**, оновлення `WATCH_LATER → WATCHED` із `updated_at` (ISO 8601 UTC).

**Позначення транзакції (`NFR-06`):** у сценаріях `1`, `2`, `3` транзакційну ділянку обгортати нативним блоком Mermaid `critical [Транзакція оцінювання (NFR-06)] ... end`.

## 3. Сценарії UC-06: кроки та комбіновані фрагменти

### Сценарій 1 (Основний - перше оцінювання, `WatchStatus` відсутній)

- **Вхід і кроки:** `Користувач` ("olena") викликає `submitRating(movieId, score=9)` для `"Тіні забутих предків"` (`average_rating = null`) → `AuthService.verifySession(token)` повертає `userId` → `RatingService.validateScore(9)` (OK) → `MovieRepository.findById(movieId)` (знайдено) → у `critical`-транзакції: `RatingRepository.findByUserAndMovie(userId, movieId)` (`null`) → `RatingRepository.create(userId, movieId, 9, ratedAtUtc)` → вибірка оцінок і `recalculateAverageRating([9])` (`HALF_UP` → `9.0`) → `MovieRepository.updateAverageRating(movieId, 9.0)` → `WatchStatusRepository.findByUserAndMovie(userId, movieId)` (`null`) → повернення результату в `WebUI`.
- **Фрагменти:** `alt [Rating відсутній / Rating існує]` (гілка створення; в альтернативній - стислий `Note: див. Сценарій 2`) та `alt [WatchStatus == WATCH_LATER / відсутній або WATCHED]` (виконується гілка `else` із `Note: WatchStatus залишається відсутнім`).

### Сценарій 2 (Альтернативний - повторне оцінювання, `WatchStatus = WATCHED`)

- **Вхід і кроки:** `Користувач` ("olena") викликає `submitRating(movieId, score=7)` для `"Тіні забутих предків"` (існує `Rating = 9`, інші оцінки `[8, 8]`, `WatchStatus = WATCHED`, `updated_at = "2026-12-01T12:00:00Z"`) → `verifySession(token) -->> userId`, `validateScore(7)`, `MovieRepository.findById(movieId)` → у `critical`-транзакції: `RatingRepository.findByUserAndMovie(userId, movieId)` (знайдено) → `RatingRepository.update(userId, movieId, 7, ratedAtUtc)` (без дубліката) → вибірка `[7, 8, 8]` і `HALF_UP` → `7.7` → `MovieRepository.updateAverageRating(movieId, 7.7)` → `WatchStatusRepository.findByUserAndMovie(userId, movieId)` (`WATCHED`) → повернення в `WebUI`.
- **Фрагменти:** `alt [Rating існує / Rating відсутній]` (гілка оновлення) та `alt [WatchStatus == WATCH_LATER / WATCHED або відсутній]` (гілка `else` із `Note: статус WATCHED та updated_at не змінюються`).

### Сценарій 3 (Граничний - автооновлення `WATCH_LATER → WATCHED`)

- **Вхід і кроки:** `Користувач` ("olena") викликає `submitRating(movieId, score=8)` для `"Земля"` (`average_rating = null`, `WatchStatus = WATCH_LATER`, `updated_at = "2026-12-01T10:00:00Z"`) → `verifySession(token) -->> userId`, `validateScore(8)`, `MovieRepository.findById(movieId)` → у `critical`-транзакції: `RatingRepository.findByUserAndMovie(userId, movieId)` (`null`) → `RatingRepository.create(userId, movieId, 8, ratedAtUtc)` → вибірка `[8]` і `HALF_UP` → `8.0` → перевірка `WatchStatus` (`WATCH_LATER`) → паралельне оновлення `Movie.average_rating = 8.0` та `WatchStatusRepository.updateStatus(userId, movieId, WATCHED, updatedAtUtc)` → повернення в `WebUI`.
- **Фрагменти:** `opt [WatchStatus.status == WATCH_LATER]` та `par [Оновлення average_rating] ... and [Оновлення WatchStatus → WATCHED] ... end` у межах `critical`-транзакції.

### Сценарій 4a (Помилковий - невалідна оцінка: `0`, `11`, `7.5`)

- **Учасники:** `Користувач`, `WebUI`, `RatingService`, `AuthService`.
- **Вхід і кроки:** `Користувач` ("olena") передає невалідне значення `score` (`0`, `11`, `7.5`) для `"Тіні забутих предків"` (`average_rating = 8.3`) → `AuthService.verifySession(token) -->> userId` → `RatingService.validateScore(score)` відхиляє значення **до** звернень до репозиторіїв → повернення `"Оцінка має бути цілим числом від 1 до 10"` у `WebUI`.
- **Фрагменти:** `loop [для кожного значення: 0, 11, 7.5]` та вкладений `alt [score неціле або поза 1..10 / валідне]` (в успішній гілці - стислий `Note: продовження основного потоку (див. Сценарії 1–3)`).

### Сценарій 4b (Помилковий - неіснуючий або видалений `Movie.id`)

- **Учасники:** `Користувач`, `WebUI`, `RatingService`, `AuthService`, `MovieRepository`.
- **Вхід і кроки:** `Користувач` ("olena") викликає `submitRating("m-deleted", 8)` → `verifySession(token) -->> userId` → `validateScore(8)` (OK) → `MovieRepository.findById("m-deleted")` повертає `null` → переривання операції без звернень до `RatingRepository` і `WatchStatusRepository` → повернення `"Фільм із зазначеним ідентифікатором не знайдено"` у `WebUI`.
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
3. Усі виклики мають реалістичні програмні назви (`submitRating(...)`, `verifySession(...)`, `validateScore(...)`, `recalculateAverageRating(...)` тощо), не використовують сурогатних `ratingId`/`watchStatusId`, а кожен синхронний виклик має явне `return`-повідомлення.
4. Кожна діаграма містить щонайменше один комбінований фрагмент (`alt`, `opt`, `loop` або `par`); на наборі діаграм представлені всі чотири типи фрагментів (`alt`, `opt`, `loop`, `par`), а транзакція (`NFR-06`) у сценаріях `1`–`3` оформлена через `critical`.
5. Activation bars коректні: активація учасника, який працює до/після умовного фрагмента або в кількох гілках, відкривається до фрагмента і закривається після нього (не обривається всередині гілок `alt`/`opt`).
6. Дотримано бізнес-інваріанти Lab 1 / Lab 2: `score` - ціле `1..10`, унікальність `(User, Movie)`, округлення `average_rating` за `HALF_UP` до 1 знака після коми, часові мітки в `ISO 8601 UTC`, нестворення `WatchStatus` за його відсутності, незмінність `updated_at` при `WATCHED`.
7. Усі 6 діаграм читабельні, не перевантажені та не містять синтаксичних помилок Mermaid (рендеряться чисто на GitHub).
