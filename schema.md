## `users`

| column name       | data type | details                   |
| ----------------- |:---------:| -------------------------:|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed         |
| `firstname`       | string    | not null                  |
| `lastname`        | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## `events`

| column name       | data type | details                        |
| ----------------- |:---------:| ------------------------------:|
| `id`              | integer   | not null, primary key          |
| `title`           | string    | not null                       |
| `description`     | text      | not null                       |
| `location`        | array     | not null, default: [ ]         |
| `lat`             | float     | not null                       |
| `lng`             | float     | not null                       |
| `image_url`       | string    | not null                       |
| `event_date`      | array     | not null, default: [ ]         |
| `organizer_id`    | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `attendances`

| column name       | data type | details                        |
| ----------------- |:---------:| ------------------------------:|
| `id`              | integer   | not null, primary key          |
| `attendant_id`    | integer   | not null, indexed, foreign key |
| `event_id`        | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `tickets`

| column name       | data type | details                        |
| ----------------- |:---------:| ------------------------------:|
| `id`              | integer   | not null, primary key          |
| `paid_type`       | boolean   | not null, default: false       |
| `title`           | string    | not null                       |
| `description`     | text      |                                |
| `price`           | integer   |                                |
| `quantity`        | integer   |                                |
| `event_id`        | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `event_types`

| column name         | data type | details                        |
| ------------------- |:---------:| ------------------------------:|
| `id`                | integer   | not null, primary key          |
| `name`              | string    | not null, unique               |
| `categories_id`     | integer   | not null, indexed, foreign key |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

## `categories`

| column name       | data type | details                        |
| ----------------- |:---------:| ------------------------------:|
| `id`              | integer   | not null, primary key          |
| `event_type_id`   | integer   | not null, indexed, foreign key |
| `event_id`        | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `bookmarks`

| column name       | data type | details                        |
| ----------------- |:---------:| ------------------------------:|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `event_id`        | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |