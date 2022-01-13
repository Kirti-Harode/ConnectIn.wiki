## **`users`**

| **column name**            | **datatype**  | **details**|   
|-----------------|----------|-------------------------------|
| `id`              | integer  | not null, unique, primary key | 
| `email`           | string   | not null, unique, indexed     | 
| `first_name`      | string   | not null, indexed             | 
| `last_name`       | string   | not null, indexed             |
| `session_token`   | string   | not null, indexed             |
| `password_digest` | string   | not null                      |
| `job_title`       | string   | not null                      |
| `company_name`    | string   | not null                      |
| `created_at`      | datetime | not null                      |
| `updated_at`      | datetime | not null                      |


* index on `session_token`, `email` unique: true
* index on `first_name`, `last_name`, `job_title`, `company_name`

## **`posts`**

| column name | data type | details                       |
|-------------|-----------|-------------------------------|
| `id`          | integer   | not null, unique, primary key |
| `body`        | string    | not null                      |
| `author_id`   | integer   | not null, indexed, unique     |
| `created_at`  | datetime  | not null                      |
| `updated_at`  | datetime  | not null                      |


* `author_id` references users
* index on `author_id`

## **`connections`**

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, unique, primary key  |
| `user_id`        | integer   | not null, indexed, foreign_key |
| `connected_user` | integer   | not null, indexed, foreign_key |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |


## **`likes`**


## **`comments`**