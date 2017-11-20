## `users`

| column name       | data type | details                   |
| ----------------- |:---------:| -------------------------:|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed         |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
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
| `location`        | string    | not null                       |
| `datetime`        | array     | not null, default: [ ]         |
| `organizer_id`    | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `attendances`

| column name       | data type | details                        |
| ----------------- |:---------:| ------------------------------:|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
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

## `categories`

| column name         | data type | details                        |
| ------------------- |:---------:| ------------------------------:|
| `id`                | integer   | not null, primary key          |
| `name`              | string    | not null, unique               |
| `categorization_id` | integer   | not null, indexed, foreign key |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

## `categorization`

| column name       | data type | details                        |
| ----------------- |:---------:| ------------------------------:|
| `id`              | integer   | not null, primary key          |
| `category_id`     | integer   | not null, unique               |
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
