### `users`

| Column Name       | Data Type | Details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `email`, `unique: true`
* index on `username`, `unique: true`
* index on `session_token`, `unique: true`

***

### `servers`

| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `name`       | string    | not null, indexed              |
| `owner_id`   | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `name`
* index on `owner_id`
* `owner_id` references `users`

***

### `channels`

| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `name`       | string    | not null, indexed              |
| `private`    | boolean   | not null                       |
| `server_id`  | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `name`
* index on `server_id`
* `server_id` references `servers`

***

### `server_members`

| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `server_id`  | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `user_id`
* index on `server_id`
* `user_id` references `users`
* `server_id` references `servers`

***

### `channel_members`

| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `channel_id` | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `user_id`
* index on `channel_id`
* `user_id` references `users`
* `channel_id` references `channels`

***

### `messages`

| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `body`       | text      | not null                       |
| `user_id`    | integer   | not null, indexed, foreign key |
| `channel_id` | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `user_id`
* index on `channel_id`
* `user_id` references `users`
* `channel_id` references `channels`