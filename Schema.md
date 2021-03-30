## `users`

| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `email`           | string    | not null              |
| `password_digest` | string    | not_null              |
| `session_token`   | string    | not_null              |

## `workspaces`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `name`       | string    | not null              |
| `creator_id` | string    | not null, foreign key |

## `users_workspace`
| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `users_id`     | integer   | not null, foreign key, indexed |
| `workspace_id` | integer   | not null, foreign key, indexed |
| `username`     | string    |                                |