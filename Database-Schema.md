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
* `has_many` connections, likes, posts, comments


## **`posts`**

| **column name** | **datatype** | **details**                        |
|-------------|-----------|-------------------------------|
| `id`          | integer   | not null, unique, primary key |
| `body`        | string    | not null                      |
| `author_id`   | integer   | not null, indexed, unique     |
| `created_at`  | datetime  | not null                      |
| `updated_at`  | datetime  | not null                      |


* `author_id` references users
* index on `author_id`
* `belongs_to` user


## **`connections`**

| **column name**    | **datatype** | **details**                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, unique, primary key  |
| `user_id`        | integer   | not null, indexed, foreign_key |
| `connected_user` | integer   | not null, indexed, foreign_key |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

* index on `user_id` 
* `user_id`, `connected_user` references users


## **`likes`**

| **column name** | **datatype** | **details**                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, unique, primary key  |
| `user_id`     | integer   | not null, indexed, foreign_key |
| `post_id`     | integer   | not null, indexed, foreign_key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `user_id` references users
* `post_id` references chirps
* index on `post_id`, `user_id`, `unique true`
* `belongs_to` user, post

## **`comments`**

| **column name**         | **datatype** | **details**                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | not null, unique, primary key  |
| `comment_author_id` | integer   | not null, indexed, foreign_key |
| `post_id`           | integer   | not null, indexed, foreign_key |
| `post_author_id`    | integer   | not null, indexed, foreign_key |
| `body`              | string    | not null                       |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

* index on `post_id`, `comment_author_id`, `post_author_id`
* `post_id`, `post_author_id` references posts
* `comment_author_id` references users
* `belongs_to` user, post


## **`companies`**

| **column name**    | **data type** | **details**                |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | not null, unique, primary key  |
| `company_name`      | string    | not null, indexed,unique       |
| `size`              | integer   | not null                       |
| `location`          | string    | not null                       |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

* index on company `id`, `company_name`, unique true