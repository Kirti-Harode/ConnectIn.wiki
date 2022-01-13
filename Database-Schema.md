`## users`

| id              | integer  | not null, unique, primary key |   |   |
|-----------------|----------|-------------------------------|---|---|
| `email`           | string   | not null, unique, indexed     |   |   |
| `first_name`      | string   | not null, indexed             |   |   |
| `last_name`       | string   | not null, indexed             |   |   |
| `session_token`   | string   | not null, indexed             |   |   |
| `password_digest` | string   | not null                      |   |   |
| `created_at`      | datetime | not null                      |   |   |
| `updated_at`      | datetime | not null                      |   |   |