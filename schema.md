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

| column name       | data type | details                   |
| ----------------- |:---------:| -------------------------:|
| `id`              | integer   | not null, primary key     |
| `title`           | string    | not null                  |
| `description`     | text      | not null                  |
| `location`        | string    | not null                  |
| `datetime`        | array     | not null, default: [ ]    |
| `organizer_id`    | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |