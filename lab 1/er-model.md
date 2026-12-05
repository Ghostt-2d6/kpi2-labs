# Декларативна ER-модель домену

```mermaid
erDiagram
    User {
        uuid id
        string username "unique"
        string email "unique"
        string password_hash
        datetime registration_date
    }

    Movie {
        uuid id
        string title
        int release_year ">= 1888"
        int duration_minutes
        string synopsis
        string poster_url
        float average_rating "derived"
    }

    Genre {
        uuid id
        string name "unique"
    }

    Person {
        uuid id
        string full_name
    }

    Rating {
        int score "1..10"
        datetime rated_at
    }

    WatchStatus {
        string status "WATCH_LATER | WATCHED"
        datetime updated_at
    }

    User ||--o{ Rating : "places"
    Movie ||--o{ Rating : "receives"

    User ||--o{ WatchStatus : "tracks"
    Movie ||--o{ WatchStatus : "tracked in"

    Movie }|--|{ Genre : "belongs to"

    Person }o--o{ Movie : "directs"
    Person }o--o{ Movie : "acts in"
```

Rating(User, Movie) — унікальна пара; WatchStatus(User, Movie) — унікальна пара.
