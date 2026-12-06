# Sequence-діаграми для `UC-06` («Оцінити фільм»)

**Система:** Інформаційна система моніторингу користувацьких оцінок фільмів.
**Опори:** ER-модель із гілки `lab1` (`User`, `Movie`, `Rating`, `WatchStatus`; природна ідентифікація `Rating` і `WatchStatus` парою `(userId, movieId)` без сурогатного `id`) та вимоги `UC-06` із гілки `lab2` (`FR-01`..`FR-07`, `NFR-03`, `NFR-05`, `NFR-06`).

> **Передумова (`UC-06 <<include>> UC-03`):** для сценаріїв з існуючим фільмом картку фільму відкрито в `WebUI` до початку взаємодії. Усі часові мітки (`rated_at`, `updated_at`) формуються та повертаються у форматі `ISO 8601 UTC` (`NFR-05`), перевірка `MovieRepository.findById` і всі операції читання/запису оцінки, рейтингу та статусу виконуються атомарно в межах `critical`-транзакції (`NFR-06`).

---

## Сценарій 1 (Основний): перше оцінювання фільму без попередніх оцінок і без `WatchStatus`

**Опис:** авторизований `Користувач` (`username="olena"`) виставляє першу оцінку `score = 9` фільму `"Тіні забутих предків"` (`release_year = 1965`, `average_rating = null`), для якого відсутні записи `Rating` та `WatchStatus`. У межах транзакції система перевіряє існування фільму, створює `Rating` за парою `(userId, movieId)`, обчислює `average_rating = 9.0` (`HALF_UP`), залишає `WatchStatus` відсутнім і повертає `RatingResult` із `rated_at` (`ISO 8601 UTC`) (`FR-01`, `FR-03`, `FR-04`, `NFR-05`, `NFR-06`).

```mermaid
sequenceDiagram
    actor User as Користувач
    participant WebUI
    participant RatingService
    participant AuthService
    participant MovieRepository
    participant RatingRepository
    participant WatchStatusRepository

    Note over User,WebUI: Передумова: "olena" відкрила картку<br/>"Тіні забутих предків" (1965, average_rating = null)

    User ->> WebUI: вибрати score = 9<br/>для "Тіні забутих предків"
    activate WebUI

    WebUI ->> RatingService: submitRating(sessionToken, movieId, score=9)
    activate RatingService

    RatingService ->> AuthService: verifySession(sessionToken)
    activate AuthService
    AuthService -->> RatingService: userId (UUID, username="olena")
    deactivate AuthService

    RatingService ->> RatingService: validateScore(9)
    activate RatingService
    RatingService -->> RatingService: valid (ціле в 1..10)
    deactivate RatingService

    critical Транзакція оцінювання (NFR-06)
        RatingService ->> MovieRepository: findById(movieId)
        activate MovieRepository
        MovieRepository -->> RatingService: Movie("Тіні забутих предків",<br/>average_rating=null)
        deactivate MovieRepository

        RatingService ->> RatingRepository: findByUserAndMovie(userId, movieId)
        activate RatingRepository
        RatingRepository -->> RatingService: null
        deactivate RatingRepository

        alt Rating відсутній
            RatingService ->> RatingRepository: create(userId, movieId,<br/>score=9, ratedAtUtc)
            activate RatingRepository
            RatingRepository -->> RatingService: Rating(userId, movieId,<br/>score=9, rated_at=ISO 8601 UTC)
            deactivate RatingRepository
        else Rating існує
            Note over RatingService,RatingRepository: оновлення наявного Rating<br/>(див. Сценарій 2)
        end

        RatingService ->> RatingRepository: findScoresByMovie(movieId)
        activate RatingRepository
        RatingRepository -->> RatingService: [9]
        deactivate RatingRepository

        RatingService ->> RatingService: recalculateAverageRating([9],<br/>HALF_UP, scale=1)
        activate RatingService
        RatingService -->> RatingService: 9.0
        deactivate RatingService

        RatingService ->> MovieRepository: updateAverageRating(movieId, 9.0)
        activate MovieRepository
        MovieRepository -->> RatingService: Movie(average_rating=9.0)
        deactivate MovieRepository

        RatingService ->> WatchStatusRepository: findByUserAndMovie(userId, movieId)
        activate WatchStatusRepository
        WatchStatusRepository -->> RatingService: null
        deactivate WatchStatusRepository

        alt WatchStatus == WATCH_LATER
            Note over RatingService,WatchStatusRepository: автооновлення WATCH_LATER -> WATCHED<br/>(див. Сценарій 3)
        else WatchStatus відсутній або WATCHED
            Note over RatingService,WatchStatusRepository: WatchStatus залишається відсутнім<br/>(новий запис не створюється)
        end
    option Помилка запису або конфлікт транзакції
        Note over RatingService,WatchStatusRepository: відкат транзакції (rollback),<br/>Rating, average_rating і WatchStatus не змінюються
    end

    RatingService -->> WebUI: RatingResult(score=9, rated_at=ISO 8601 UTC,<br/>average_rating=9.0, watchStatus=null)
    deactivate RatingService

    WebUI -->> User: показати оцінку 9 та оновлений рейтинг 9.0
    deactivate WebUI
```

---

## Сценарій 2 (Альтернативний): повторне оцінювання оновлює наявну оцінку і не змінює `WatchStatus`

**Опис:** авторизований `Користувач` (`username="olena"`) змінює власну оцінку фільму `"Тіні забутих предків"` з `9` на `7` (інші оцінки `[8, 8]`, поточний `average_rating = 8.3`, `WatchStatus = WATCHED`, `updated_at = "2026-12-01T12:00:00Z"`). У межах транзакції система перевіряє фільм, оновлює існуючий `Rating` без створення дубліката, перераховує `average_rating = 7.7` (`HALF_UP`), не змінює `WatchStatus` і його `updated_at` та повертає `RatingResult` із `rated_at` і `updated_at` (`FR-02`, `FR-03`, `FR-04`, `NFR-05`, `NFR-06`).

```mermaid
sequenceDiagram
    actor User as Користувач
    participant WebUI
    participant RatingService
    participant AuthService
    participant MovieRepository
    participant RatingRepository
    participant WatchStatusRepository

    Note over User,WebUI: Передумова: "olena" має Rating=9, інші [8, 8] (avg=8.3),<br/>WatchStatus=WATCHED (updated_at="2026-12-01T12:00:00Z")

    User ->> WebUI: змінити score на 7<br/>для "Тіні забутих предків"
    activate WebUI

    WebUI ->> RatingService: submitRating(sessionToken, movieId, score=7)
    activate RatingService

    RatingService ->> AuthService: verifySession(sessionToken)
    activate AuthService
    AuthService -->> RatingService: userId (UUID, username="olena")
    deactivate AuthService

    RatingService ->> RatingService: validateScore(7)
    activate RatingService
    RatingService -->> RatingService: valid (ціле в 1..10)
    deactivate RatingService

    critical Транзакція оцінювання (NFR-06)
        RatingService ->> MovieRepository: findById(movieId)
        activate MovieRepository
        MovieRepository -->> RatingService: Movie("Тіні забутих предків",<br/>average_rating=8.3)
        deactivate MovieRepository

        RatingService ->> RatingRepository: findByUserAndMovie(userId, movieId)
        activate RatingRepository
        RatingRepository -->> RatingService: Rating(userId, movieId, score=9)
        deactivate RatingRepository

        alt Rating існує
            RatingService ->> RatingRepository: update(userId, movieId,<br/>score=7, ratedAtUtc)
            activate RatingRepository
            RatingRepository -->> RatingService: Rating(userId, movieId,<br/>score=7, rated_at=ISO 8601 UTC)
            deactivate RatingRepository
            Note over RatingRepository: дублікат для пари (userId, movieId)<br/>не створюється
        else Rating відсутній
            Note over RatingService,RatingRepository: створення нового Rating<br/>(див. Сценарій 1)
        end

        RatingService ->> RatingRepository: findScoresByMovie(movieId)
        activate RatingRepository
        RatingRepository -->> RatingService: [7, 8, 8]
        deactivate RatingRepository

        RatingService ->> RatingService: recalculateAverageRating([7, 8, 8],<br/>HALF_UP, scale=1)
        activate RatingService
        RatingService -->> RatingService: 7.7
        deactivate RatingService

        RatingService ->> MovieRepository: updateAverageRating(movieId, 7.7)
        activate MovieRepository
        MovieRepository -->> RatingService: Movie(average_rating=7.7)
        deactivate MovieRepository

        RatingService ->> WatchStatusRepository: findByUserAndMovie(userId, movieId)
        activate WatchStatusRepository
        WatchStatusRepository -->> RatingService: WatchStatus(WATCHED,<br/>updated_at="2026-12-01T12:00:00Z")
        deactivate WatchStatusRepository

        alt WatchStatus == WATCH_LATER
            Note over RatingService,WatchStatusRepository: автооновлення WATCH_LATER -> WATCHED<br/>(див. Сценарій 3)
        else WatchStatus == WATCHED або відсутній
            Note over RatingService,WatchStatusRepository: статус WATCHED та<br/>updated_at="2026-12-01T12:00:00Z" не змінюються
        end
    option Помилка запису або конфлікт транзакції
        Note over RatingService,WatchStatusRepository: відкат транзакції (rollback),<br/>Rating, average_rating і WatchStatus не змінюються
    end

    RatingService -->> WebUI: RatingResult(score=7, rated_at=ISO 8601 UTC,<br/>average_rating=7.7, watchStatus=WATCHED,<br/>updated_at="2026-12-01T12:00:00Z")
    deactivate RatingService

    WebUI -->> User: показати оновлену оцінку 7 та рейтинг 7.7
    deactivate WebUI
```

---

## Сценарій 3 (Граничний): оцінювання фільму зі статусом `WATCH_LATER` переводить його у `WATCHED`

**Опис:** авторизований `Користувач` (`username="olena"`) виставляє першу оцінку `score = 8` фільму `"Земля"` (`release_year = 1930`, `average_rating = null`), який має `WatchStatus = WATCH_LATER` (`updated_at = "2026-12-01T10:00:00Z"`). У межах транзакції система перевіряє фільм, створює `Rating`, паралельно зчитує оцінки фільму та `WatchStatus`, перераховує й оновлює `average_rating = 8.0` (`HALF_UP`), умовно переводить `WatchStatus` із `WATCH_LATER` у `WATCHED` із новим `updated_at` (`ISO 8601 UTC`) та повертає `RatingResult` (`FR-01`, `FR-03`, `FR-04`, `NFR-05`, `NFR-06`).

```mermaid
sequenceDiagram
    actor User as Користувач
    participant WebUI
    participant RatingService
    participant AuthService
    participant MovieRepository
    participant RatingRepository
    participant WatchStatusRepository

    Note over User,WebUI: Передумова: "Земля" (1930, average_rating=null),<br/>Rating відсутній, WatchStatus=WATCH_LATER (2026-12-01T10:00:00Z)

    User ->> WebUI: вибрати score = 8 для "Земля"
    activate WebUI

    WebUI ->> RatingService: submitRating(sessionToken, movieId, score=8)
    activate RatingService

    RatingService ->> AuthService: verifySession(sessionToken)
    activate AuthService
    AuthService -->> RatingService: userId (UUID, username="olena")
    deactivate AuthService

    RatingService ->> RatingService: validateScore(8)
    activate RatingService
    RatingService -->> RatingService: valid (ціле в 1..10)
    deactivate RatingService

    critical Транзакція оцінювання (NFR-06)
        RatingService ->> MovieRepository: findById(movieId)
        activate MovieRepository
        MovieRepository -->> RatingService: Movie("Земля", average_rating=null)
        deactivate MovieRepository

        RatingService ->> RatingRepository: findByUserAndMovie(userId, movieId)
        activate RatingRepository
        RatingRepository -->> RatingService: null
        deactivate RatingRepository

        alt Rating відсутній
            RatingService ->> RatingRepository: create(userId, movieId,<br/>score=8, ratedAtUtc)
            activate RatingRepository
            RatingRepository -->> RatingService: Rating(userId, movieId,<br/>score=8, rated_at=ISO 8601 UTC)
            deactivate RatingRepository
        else Rating існує
            Note over RatingService,RatingRepository: оновлення наявного Rating<br/>(див. Сценарій 2)
        end

        par Вибірка оцінок фільму
            RatingService ->> RatingRepository: findScoresByMovie(movieId)
            activate RatingRepository
            RatingRepository -->> RatingService: [8]
            deactivate RatingRepository
        and Перевірка WatchStatus
            RatingService ->> WatchStatusRepository: findByUserAndMovie(userId, movieId)
            activate WatchStatusRepository
            WatchStatusRepository -->> RatingService: WatchStatus(WATCH_LATER,<br/>updated_at="2026-12-01T10:00:00Z")
            deactivate WatchStatusRepository
        end

        RatingService ->> RatingService: recalculateAverageRating([8],<br/>HALF_UP, scale=1)
        activate RatingService
        RatingService -->> RatingService: 8.0
        deactivate RatingService

        RatingService ->> MovieRepository: updateAverageRating(movieId, 8.0)
        activate MovieRepository
        MovieRepository -->> RatingService: Movie(average_rating=8.0)
        deactivate MovieRepository

        opt WatchStatus.status == WATCH_LATER
            RatingService ->> WatchStatusRepository: updateStatus(userId, movieId,<br/>WATCHED, updatedAtUtc)
            activate WatchStatusRepository
            WatchStatusRepository -->> RatingService: WatchStatus(WATCHED,<br/>updated_at=ISO 8601 UTC)
            deactivate WatchStatusRepository
        end
    option Помилка запису або конфлікт транзакції
        Note over RatingService,WatchStatusRepository: відкат транзакції (rollback),<br/>Rating, average_rating і WatchStatus не змінюються
    end

    RatingService -->> WebUI: RatingResult(score=8, rated_at=ISO 8601 UTC,<br/>average_rating=8.0, watchStatus=WATCHED,<br/>updated_at=ISO 8601 UTC)
    deactivate RatingService

    WebUI -->> User: показати оцінку 8, рейтинг 8.0<br/>та статус WATCHED
    deactivate WebUI
```

---

## Сценарій 4a (Помилковий): відхилення оцінки поза межами `1..10` або нецілого значення

**Опис:** авторизований `Користувач` (`username="olena"`) намагається виставити невалідне значення `score` (`0`, `11`, `7.5`) для існуючого фільму `"Тіні забутих предків"` (`average_rating = 8.3`). Після перевірки сесії `RatingService.validateScore(score)` відхиляє кожне значення до будь-яких звернень до репозиторіїв і повертає повідомлення `"Оцінка має бути цілим числом від 1 до 10"` (`FR-05`, `NFR-05`).

```mermaid
sequenceDiagram
    actor User as Користувач
    participant WebUI
    participant RatingService
    participant AuthService

    Note over User,AuthService: Передумова: "olena" авторизована, "Тіні забутих предків"<br/>має average_rating = 8.3, Rating і WatchStatus відсутні

    loop для кожного значення: 0, 11, 7.5
        User ->> WebUI: виставити score (0 / 11 / 7.5)<br/>для "Тіні забутих предків"
        activate WebUI

        WebUI ->> RatingService: submitRating(sessionToken, movieId, score)
        activate RatingService

        RatingService ->> AuthService: verifySession(sessionToken)
        activate AuthService
        AuthService -->> RatingService: userId (UUID, username="olena")
        deactivate AuthService

        RatingService ->> RatingService: validateScore(score)
        activate RatingService
        RatingService -->> RatingService: invalid (неціле або поза 1..10)
        deactivate RatingService

        alt score неціле або поза 1..10
            Note over RatingService: Звернень до MovieRepository, RatingRepository<br/>і WatchStatusRepository немає (average_rating = 8.3)
            RatingService -->> WebUI: ValidationError("Оцінка має бути<br/>цілим числом від 1 до 10")
            WebUI -->> User: показати помилку "Оцінка має бути<br/>цілим числом від 1 до 10"
        else score валідне (ціле 1..10)
            Note over RatingService: продовження основного потоку<br/>(див. Сценарії 1–3)
        end

        deactivate RatingService
        deactivate WebUI
    end
```

---

## Сценарій 4b (Помилковий): відхилення спроби оцінити неіснуючий або видалений `Movie.id`

**Опис:** авторизований `Користувач` (`username="olena"`) намагається виставити оцінку `score = 8` для фільму з відсутнім у каталозі ідентифікатором `"m-deleted"`. Після перевірки сесії та валідації оцінки `MovieRepository.findById("m-deleted")` повертає `null`, операція переривається без звернень до `RatingRepository` і `WatchStatusRepository`, а користувачу повертається повідомлення `"Фільм із зазначеним ідентифікатором не знайдено"` (`FR-06`, `NFR-05`).

```mermaid
sequenceDiagram
    actor User as Користувач
    participant WebUI
    participant RatingService
    participant AuthService
    participant MovieRepository

    Note over User,MovieRepository: Передумова: "olena" авторизована,<br/>Movie з id = "m-deleted" відсутній у каталозі

    User ->> WebUI: виставити score = 8 для "m-deleted"
    activate WebUI

    WebUI ->> RatingService: submitRating(sessionToken, "m-deleted", score=8)
    activate RatingService

    RatingService ->> AuthService: verifySession(sessionToken)
    activate AuthService
    AuthService -->> RatingService: userId (UUID, username="olena")
    deactivate AuthService

    RatingService ->> RatingService: validateScore(8)
    activate RatingService
    RatingService -->> RatingService: valid (ціле в 1..10)
    deactivate RatingService

    RatingService ->> MovieRepository: findById("m-deleted")
    activate MovieRepository
    MovieRepository -->> RatingService: null
    deactivate MovieRepository

    alt Movie не знайдено
        Note over RatingService,MovieRepository: Звернень до RatingRepository і WatchStatusRepository<br/>немає, записи не створюються
        RatingService -->> WebUI: NotFoundError("Фільм із зазначеним<br/>ідентифікатором не знайдено")
        WebUI -->> User: показати помилку "Фільм із зазначеним<br/>ідентифікатором не знайдено"
    else Movie знайдено
        Note over RatingService: продовження основного потоку<br/>(див. Сценарії 1–3)
    end

    deactivate RatingService
    deactivate WebUI
```

---

## Сценарій 4c (Помилковий): відхилення спроби оцінювання неавторизованим `Гостем`

**Опис:** неавторизований `Гість` намагається виставити оцінку `score = 8` фільму `"Тіні забутих предків"` (`average_rating = 8.3`). `AuthService.verifySession(token)` повертає `401 Unauthorized`, операція негайно відхиляється без звернень до репозиторіїв, а `WebUI` показує повідомлення `"Оцінювання доступне лише авторизованим користувачам"` і пропонує увійти в обліковий запис (`UC-05`) (`FR-07`, `NFR-05`).

```mermaid
sequenceDiagram
    actor Guest as Гість
    participant WebUI
    participant RatingService
    participant AuthService

    Note over Guest,AuthService: Передумова: неавторизований Гість,<br/>"Тіні забутих предків" має average_rating = 8.3

    Guest ->> WebUI: спроба виставити score = 8<br/>для "Тіні забутих предків"
    activate WebUI

    WebUI ->> RatingService: submitRating(sessionToken=null,<br/>movieId, score=8)
    activate RatingService

    RatingService ->> AuthService: verifySession(sessionToken=null)
    activate AuthService
    AuthService -->> RatingService: 401 Unauthorized
    deactivate AuthService

    alt сесія відсутня або невалідна
        Note over RatingService: Звернень до MovieRepository, RatingRepository<br/>і WatchStatusRepository немає (average_rating = 8.3)
        RatingService -->> WebUI: UnauthorizedError(401, "Оцінювання доступне<br/>лише авторизованим користувачам")
        WebUI -->> Guest: показати "Оцінювання доступне лише<br/>авторизованим користувачам" і вхід (UC-05)
    else сесія валідна
        Note over RatingService: продовження основного потоку<br/>(див. Сценарії 1–3)
    end

    deactivate RatingService
    deactivate WebUI
```
