## `users`

| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `email`           | string    | not null              |
| `password_digest` | string    | not_null              |
| `session_token`   | string    | not_null              |

## `messages`
| column name         | data type | details                          |
|---------------------|-----------|----------------------------------|
| `id`                | integer   | not null, primary key            |
| `parent_comment_id` | integer   |                                  |
| `content`           | string    | not null                         |
| `sender_id`         | integer   | not null, `foreign key`, indexed |
| `created_at`        | date_time | not null                         |
| `channel_dms_id`    | integer   | not null, `foreign key`, indexed |
* `sender_id` references `users`
* `channel_dms_id` references `channel_dms`

## `workspaces`
| column name  | data type | details                 |
|--------------|-----------|-------------------------|
| `id`         | integer   | not null, primary key   |
| `name`       | string    | not null                |
| `creator_id` | integer   | not null, `foreign key` |
* `creator_id` references `users`

## `users_workspaces`
| column name    | data type | details                          |
|----------------|-----------|----------------------------------|
| `users_id`     | integer   | not null, `foreign key`, indexed |
| `workspace_id` | integer   | not null, `foreign key`, indexed |
| `username`     | string    |                                  |
* `users_id` references `users`
* `workspace_id` references `workspace`

## `channel_dms`
| column name       | data type | details                          |
|-------------------|-----------|----------------------------------|
| `id`              | integer   | not null, primary key            |
| `channel`         | boolean   | not null                         |
| `private`         | boolean   | not null                         |
| `title`           | string    | not null                         |
| `creator_id`      | integer   | not null, `foreign key`, indexed |
| `created_at`      | date_time | not null                         |
| `updated_at`      | date_time | not null                         |  
* `creator_id` references `users`

## `users_channel_dms`
| column name     | data type | details                          |
|-----------------|-----------|----------------------------------|
| `users_id`      | integer   | not null, `foreign key`, indexed |
| `channel_dm_id` | integer   | not null, `foreign key`, indexed |
* `users_id` references `users`
* `channel_dm_id` references `channel_dms`
