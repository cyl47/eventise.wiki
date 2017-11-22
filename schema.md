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
| `address`         | array     | not null, default: [ ]         |
| `lat`             | float     | not null                       |
| `lng`             | float     | not null                       |
| `image_url`       | string    | not null                       |
| `start_date`      | date      | not null, default: [ ]         |
| `end_date`        | date      | not null, default: [ ]         |
| `organizer_id`    | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `orders` (joint table)

| column name       | data type | details                        |
| ----------------- |:---------:| ------------------------------:|
| `id`              | integer   | not null, primary key          |
| `purchaser_id`    | integer   | not null, indexed, foreign key |
| `ticket_id`       | integer   | not null, indexed, foreign key |
| `quantity`        | integer   | not null, indexed, foreign key |
| `event_id`        | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `tickets` (created upon an event)

| column name       | data type | details                        |
| ----------------- |:---------:| ------------------------------:|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null                       |
| `description`     | text      |                                |
| `price`           | integer   |                                |
| `quantity`        | integer   |                                |
| `event_id`        | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `categories`

| column name       | data type | details                        |
| ----------------- |:---------:| ------------------------------:|
| `id`              | integer   | not null, primary key          |
| `name`            | integer   | not null, indexed, foreign key, restricted values |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `categorizations` (joint table)

| column name       | data type | details                        |
| ----------------- |:---------:| ------------------------------:|
| `id`              | integer   | not null, primary key          |
| `category_id`     | integer   | not null, indexed, foreign key, restricted values |
| `event_id`        | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `bookmarks` (joint table)

| column name       | data type | details                        |
| ----------------- |:---------:| ------------------------------:|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `event_id`        | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |