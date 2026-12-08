# Специфікація діаграми компонентів (`lab 5`)

## 1. Контекст, архітектурний стиль та нотація

- **Мета:** описати компонентну архітектуру Інформаційної системи моніторингу користувацьких оцінок фільмів, об'єднавши артефакти `lab1–lab4` (`UC-01..UC-08`, `FR-01..FR-07`, `NFR-01..NFR-06`).
- **Архітектурний стиль:** модульний моноліт із шаровою архітектурою (`UI → API → Services → Repositories → DB`). Стиль повністю покриває навантаження `NFR-02` (500 одночасних користувачів, 100 RPS) і забезпечує прості локальні ACID-транзакції для `NFR-06` без оверхеду розподілених транзакцій.
- **Нотація:** PlantUML UML Component Diagram (`.puml` + `.svg`). PlantUML обрано замість Mermaid, оскільки він нативно підтримує стандартні UML provided- (`()-`, lollipop) та required-інтерфейси (`)-`, socket), пакети й межі системи та вже використовується в проєкті (`lab2`, `lab4`).
- **Цільові файли:** `lab 5/component-diagram.puml` (вихідний код) та `lab 5/component-diagram.svg` (рендер).

## 2. Межа системи та зовнішні елементи

Усередині межі системи (`Movie Rating System`) розміщуються всі 5 внутрішніх шарів (UI, API, Services, Repositories, DB). За межею системи знаходяться:

- **Зовнішні актори (`lab2`):** `Відвідувач` (`Гість` / `Користувач`) - взаємодіє з `WebUI` через браузер по HTTPS (адаптивний UI `NFR-01`, UTF-8 `NFR-05`).
- **Зовнішня система:** `External Media Storage / CDN` (`<<External>>`) - зовнішній хостинг зображень постерів за `Movie.poster_url` (`lab1`); `WebUI` споживає його у режимі read-only по HTTPS (`IMediaDelivery`).

## 3. Внутрішні компоненти системи (трасування до `lab1–lab4`)

| Шар                    | Компонент (стереотип)                         | Відповідальність і трасування                                                                                                                                                                                                                                                           |
| ---------------------- | --------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Presentation (UI)      | `WebUI` (`<<UI>>`)                            | Клієнтський веб-інтерфейс (`UC-01..UC-08`, `NFR-01`, `NFR-05`); ініціює запити та обробляє `RatingResult`/`ErrorResponse` і таймаути (`lab3`, `lab4`).                                                                                                                                  |
| API / Entry            | `REST API / API Gateway` (`<<API>>`)          | Єдина точка входу по HTTPS (TLS 1.2+), маршрутизація запитів і передача `sessionToken` до сервісів, rate-limiting на вхід (`NFR-04`), уніфіковані `ErrorResponse` (`400/401/404/409/500/503`). _Транспортний фасад над сервісами, абстрагований у `lab3`/`lab4` для фокусу на `UC-06`._ |
| Application (Services) | `AuthService` (`<<Service>>`)                 | Реєстрація (`UC-04`), вхід (`UC-05`), перевірка сесії `verifySession` (`lab3`/`lab4`), хешування паролів `Argon2id`/`bcrypt` (`NFR-04`).                                                                                                                                                |
| Application (Services) | `CatalogService` (`<<Service>>`)              | Перегляд каталогу (`UC-01`), комбінована фільтрація за `Genre`/`release_year` (`UC-02`, `NFR-03`), картка фільму з `Person` та `average_rating` (`UC-03`).                                                                                                                              |
| Application (Services) | `RatingService` (`<<Service>>`)               | Оркестратор `UC-06`: `submitRating`, перевірка сесії через `AuthService`, валідація оцінки `1..10`, перерахунок `average_rating` (`HALF_UP`, `NFR-03`), керування ACID-транзакцією (`commit`/`rollback`, `NFR-06`, `ISO 8601 UTC` `NFR-05`, `lab3`/`lab4`).                             |
| Application (Services) | `WatchlistService` (`<<Service>>`)            | Перевірка сесії через `AuthService`, керування статусами `WATCH_LATER` / `WATCHED` (`UC-07`), перевірка існування `Movie` та формування власних списків фільмів (`UC-08`).                                                                                                              |
| Data Access            | `UserRepository` (`<<Repository>>`)           | CRUD-доступ до `User` (`lab1`).                                                                                                                                                                                                                                                         |
| Data Access            | `MovieRepository` (`<<Repository>>`)          | Доступ до `Movie`, `Genre`, `Person`: `findById`, `updateAverageRating` (`lab3`/`lab4`), запити каталогу та фільтрації (`UC-01..UC-03`).                                                                                                                                                |
| Data Access            | `RatingRepository` (`<<Repository>>`)         | Доступ до `Rating`: `findByUserAndMovie`, `create`, `update`, `findScoresByMovie` (`lab3`/`lab4`).                                                                                                                                                                                      |
| Data Access            | `WatchStatusRepository` (`<<Repository>>`)    | Доступ до `WatchStatus`: `findByUserAndMovie`, `updateStatus` (`lab3`/`lab4`) та вибірка списків (`UC-07`, `UC-08`).                                                                                                                                                                    |
| Data Storage           | `Relational DB (PostgreSQL)` (`<<Database>>`) | Зберігання таблиць `User`, `Movie`, `Genre`, `Person`, `Rating`, `WatchStatus` (`lab1`), обмежень унікальності (`username`, `email`, `(userId, movieId)`) та ACID-транзакцій (`NFR-06`).                                                                                                |

## 4. Provided / Required інтерфейси та обмеження залежностей

- `REST API / API Gateway` **provides** `IHttpRestApi` (`HTTPS/JSON, TLS 1.2+, rate-limiting NFR-04`) ← **required** by `WebUI`.
- `AuthService` **provides** `IAuthApi` (`UC-04, UC-05; Argon2id/bcrypt NFR-04`) ← **required** by `REST API / API Gateway`; **provides** `ISessionVerifier` (`verifySession`) ← **required** by `RatingService`, `WatchlistService`.
- `CatalogService` **provides** `ICatalogApi` (`UC-01..UC-03, filter NFR-03`) ← **required** by `REST API / API Gateway`.
- `RatingService` **provides** `IRatingApi` (`submitRating, UC-06, NFR-03`) ← **required** by `REST API / API Gateway`.
- `WatchlistService` **provides** `IWatchlistApi` (`UC-07, UC-08`) ← **required** by `REST API / API Gateway`.
- `UserRepository` **provides** `IUserRepository` (`User CRUD`) ← **required** by `AuthService`.
- `MovieRepository` **provides** `IMovieRepository` (`findById, updateAverageRating, filter`) ← **required** by `CatalogService`, `RatingService`, `WatchlistService`.
- `RatingRepository` **provides** `IRatingRepository` (`findByUserAndMovie, create, update, findScoresByMovie`) ← **required** by `RatingService`.
- `WatchStatusRepository` **provides** `IWatchStatusRepository` (`findByUserAndMovie, updateStatus, findByUser`) ← **required** by `RatingService`, `WatchlistService`.
- `Relational DB (PostgreSQL)` **provides** `ISqlConnection` (`SQL / ACID Transactions, ISO 8601 UTC, NFR-05, NFR-06`) ← **required** by `UserRepository`, `MovieRepository`, `RatingRepository`, `WatchStatusRepository`.
- `External Media Storage / CDN` **provides** `IMediaDelivery` (`HTTPS GET poster_url`) ← **required** by `WebUI`.

**Архітектурні обмеження:**

1. Заборонено циклічні залежності між сервісами Application Layer.
2. Заборонено прямі звернення `WebUI` або `REST API / API Gateway` до репозиторіїв чи БД в обхід сервісів.

## 5. Поза обсягом (Out of Scope)

- Зовнішні інтеграції `OAuth2/SSO`, `Payment`, `SMS/Email`, імпорт метаданих із `TMDb/IMDb` (відсутні в `lab1`, явно виключені в `lab2`).
- Адмін-панель і керування каталогом (`User` у `lab1` не містить ролі адміністратора).
- Топологія розгортання (Deployment Diagram: Kubernetes, балансувальники, репліки БД, брокери повідомлень, кеш-кластери).
- Програмна реалізація, OpenAPI-специфікація та SQL/DDL-скрипти.

## 6. Критерії прийняття (Acceptance Criteria)

1. **Нотація та артефакти:** використано нативну UML Component Diagram у PlantUML; створено `lab 5/component-diagram.puml` і коректно відрендерено `lab 5/component-diagram.svg`.
2. **Межа системи:** усі 5 внутрішніх шарів розміщено всередині межі системи; актори (`Відвідувач` / `Гість` / `Користувач`) та `External Media Storage / CDN` - поза її межами.
3. **Повнота й узгодженість імен:** присутні всі 11 внутрішніх компонентів із розділу 3; назви `WebUI`, `AuthService`, `RatingService`, `MovieRepository`, `RatingRepository`, `WatchStatusRepository` на 100% збігаються з `lab3`/`lab4`.
4. **Контракти та залежності:** кожна міжкомпонентна взаємодія оформлена через явні provided (`()-`) / required (`)-`) інтерфейси з розділу 4; відсутні циклічні залежності між сервісами та прямі звернення `WebUI`/`REST API` до репозиторіїв чи БД.
5. **Трасованість:** усі компоненти й інтерфейси трасуються до сутностей `lab1`, вимог `lab2` (`UC-01..UC-08`, `NFR-01..NFR-06`), методів `lab3` та транзакційного потоку `lab4`; підписи репозиторних інтерфейсів містять ключові операції з розділу 4, а всі `NFR-01..NFR-06` (включно з `NFR-03` на `ICatalogApi`/`IRatingApi` та `NFR-04` rate-limiting і `Argon2id`/`bcrypt`) явно відображені на діаграмі; елементи Out of Scope відсутні.
6. **Читабельність:** компоненти візуально згруповані за шарами, стрілки не утворюють хаотичних перетинів, підписи інтерфейсів та стереотипи не накладаються і не впираються в межі пакетів; зокрема `ISessionVerifier` та його зв'язки від `RatingService` і `WatchlistService` залишаються в межах `Application Layer (Services)` і не перетинають інтерфейси/підписи сусідніх шарів, а взаємодія `External Media Storage / CDN → IMediaDelivery ← WebUI` оформлена компактно на рівні `Presentation Layer`.
