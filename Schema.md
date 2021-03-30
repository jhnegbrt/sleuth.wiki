## `users`

| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `email`           | string    | not null              |
| `password_digest` | string    | not_null              |
| `session_token`   | string    | not_null              |