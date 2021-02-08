## `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |
## `servers`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `name`          | string        | not null, indexed, unique      |
| `owner_id`      | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* `owner_id` references the `users` table
## `channels`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `name`          | string        | not null, indexed, unique      |
| `channel_id`     | integer       | not null, indexed, foreign key |
| `topic`         | string        |                                |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* `server_id` references the `servers` table
* `topic` is optional
## `groups`
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `name`          | string        | not null, indexed     |
| `owner_id`      | integer       | not null, indexed, foreign key     |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |
* `owner_id` references the `users` table
## `messages`
## `user_servers`
## `user_groups`