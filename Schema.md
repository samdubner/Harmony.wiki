## `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |
* index on `username, unique: true`
* index on `session_token, unique: true`

## `servers`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `name`          | string        | not null, indexed              |
| `owner_id`      | integer       | not null, indexed, foreign key |
| `invite`        | string        | not null, indexed, unique      |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* `owner_id` references the `users` table
* index on `name`
* index on `owner_id`
* index on `invite, unique: true`

## `channels`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `name`          | string        | not null, indexed, unique      |
| `server_id`     | integer       | not null, indexed, foreign key |
| `topic`         | string        |                                |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* `server_id` references the `servers` table
* `topic` is optional
* index on `[channel_id, name], unique: true`

## `groups`
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `name`          | string        | not null              |
| `owner_id`      | integer       | not null, indexed, foreign key     |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |
* `owner_id` references the `users` table
* index on `owner_id`

## `messages`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `content`       | text          | not null                       |
| `owner_id`      | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* `owner_id` references the `users` table
* index on `owner_id`

## `user_servers`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `server_id`     | integer       | not null, indexed, foreign key |
| `user_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* `server_id` references the `servers` table
* `user_id` references the `users` table
* index on `server_id`
* index on `user_id`

## `user_groups`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `group_id`      | integer       | not null, indexed, foreign key |
| `user_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* `group_id` references the `groups` table
* `user_id` references the `users` table
* index on `group_id`
* index on `user_id`