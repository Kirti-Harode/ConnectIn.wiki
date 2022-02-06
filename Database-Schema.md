## **`users`**

| **column name**            | **datatype**  | **details**|   
|-----------------|----------|-------------------------------|
| `id`              | integer  | not null, unique, primary key | 
| `email`           | string   | not null, unique, indexed     | 
| `fname`      | string   | not null, indexed             | 
| `lname`       | string   | not null, indexed             |
| `session_token`   | string   | not null, indexed             |
| `password_digest` | string   | not null                      |
| `bio`       | string   | not null                      |
| `pronouns`    | string   | not null                      |
| `location`    | string   | not null                      |
| `created_at`      | datetime | not null                      |
| `updated_at`      | datetime | not null                      |


* index on `session_token`, `email` unique: true
* index on `fname`, `lname`
* `has_many` connections, likes, posts, comments, educations, experiences
* `has_on` about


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
* `belongs_to` author


## **`connections`**

| **column name**    | **datatype** | **details**                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, unique, primary key  |
| `connector_id`        | integer   | not null, indexed, foreign_key |
| `connectee_id` | integer   | not null, indexed, foreign_key |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

* index on `connector_id,connectee_id` references users



## **`likes`**

| **column name** | **datatype** | **details**                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, unique, primary key  |
| `liker_id`     | integer   | not null, indexed, foreign_key |
| `likeable_id`     | integer   | not null, indexed, foreign_key |
| `likeable_item`  | string  | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `liker_id` references users
* `post_id` references chirps
* index on `likeable_id`, `liker_id`, `unique true`
* `belongs_to` user, likeable_item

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