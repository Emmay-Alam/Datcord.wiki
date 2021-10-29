### **`users`**

| **Column Name**       | **Data Type** | **Details**                   |
|-----------------------|---------------|-------------------------------|
| `id`                  | integer       | not null, primary key         |
| `email`               | string        | not null, indexed, unique     |
| `username`            | string        | not null, indexed, unique     |
| `tag`                 | integer       | not null                      |
| `password_digest`     | string        | not null                      |
| `session_token`       | string        | not null, indexed, unique     |
| `created_at`          | datetime      | not null                      |
| `updated_at`          | datetime      | not null                      |

* index on `email, unique: true`
* index on `username, unique: true`
* index on `session_token, unique: true`

***

### **`friends`**

| **Column Name**  | **Data Type** | **Details**                        |
|------------------|---------------|------------------------------------|
| `id`             | integer       | not null, primary key              |
| `friend1_id`     | integer       | not null, indexed, foreign key     |
| `friend2_id`     | integer       | not null, indexed, foreign key     |
| `created_at`     | datetime      | not null                           |
| `updated_at`     | datetime      | not null                           |

* `friend1_id` and `friend2_id` references `users`
* index on `[friend1_id, friend2_id]`

***

### **`direct_messages`**

| **Column Name**  | **Data Type** | **Details**               |
|------------------|---------------|---------------------------|
| `id`             | integer       | not null, primary key     |
| `name`           | string        | not null                  |
| `created_at`     | datetime      | not null                  |
| `updated_at`     | datetime      | not null                  |

* `name`
    * Direct Messages - name will be username of the recipient
    * Group Messages - name will by default be usernames of all members, sorted alphabetically

***

### **`servers`**

| **Column Name**  | **Data Type** | **Details**                        |
|------------------|---------------|------------------------------------|
| `id`             | integer       | not null, primary key              |
| `name`           | string        | not null, indexed                  |
| `owner_id`       | integer       | not null, indexed, foreign key     |
| `created_at`     | datetime      | not null                           |
| `updated_at`     | datetime      | not null                           |

* `owner_id` references `users`
* index on `name`
* index on `owner_id`

***

### **`channels`**

| **Column Name**  | **Data Type** | **Details**                        |
|------------------|---------------|------------------------------------|
| `id`             | integer       | not null, primary key              |
| `name`           | string        | not null, indexed                  |
| `server_id`      | integer       | not null, indexed, foreign key     |
| `created_at`     | datetime      | not null                           |
| `updated_at`     | datetime      | not null                           |

* `server_id` references `servers`
* index on `name`
* index on `server_id`

***

### **`memberships`**

| **Column Name**       | **Data Type** | **Details**                        |
|-----------------------|---------------|------------------------------------|
| `id`                  | integer       | not null, primary key              |
| `user_id`             | integer       | not null, indexed, foreign key     |
| `membership_type`     | string        | not null, indexed                  |
| `membership_id`       | integer       | not null, indexed, foreign key     |
| `created_at`          | datetime      | not null                           |
| `updated_at`          | datetime      | not null                           |

* `user_id` references `users`
* `membership_id` references `servers` or `direct_messages`
* index on `user_id`
* index on `[membership_type, membership_id]`
* index on `[membership_type, membership_id, user_id]`

***

### **`channel_members`**

| **Column Name**  | **Data Type** | **Details**                        |
|------------------|---------------|------------------------------------|
| `id`             | integer       | not null, primary key              |
| `user_id`        | integer       | not null, indexed, foreign key     |
| `channel_id`     | integer       | not null, indexed, foreign key     |
| `created_at`     | datetime      | not null                           |
| `updated_at`     | datetime      | not null                           |

* index on `user_id`
* index on `channel_id`
* `user_id` references `users`
* `channel_id` references `channels`

***

### **`messages`**

| **Column Name**        | **Data Type** | **Details**                        |
|------------------------|---------------|------------------------------------|
| `id`                   | integer       | not null, primary key              |
| `body`                 | text          | not null                           |
| `user_id`              | integer       | not null, indexed, foreign key     |
| `message_type`         | string        | not null, indexed                  |
| `message_type_id`      | integer       | not null, indexed, foreign key     |
| `created_at`           | datetime      | not null                           |
| `updated_at`           | datetime      | not null                           |

* `user_id` references `users`
* `message_type_id` references `channels` or `direct_messages`
* index on `user_id`
* index on `[message_type, message_type_id]`
* index on `[message_type, message_type_id, user_id]`