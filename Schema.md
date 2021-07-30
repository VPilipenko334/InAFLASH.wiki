## Database Schema for InAFLASH: <br>
## `Users Table`
| **column name**     | **data type** | **details**                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`     | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`


## `Photos Table `
| **column name**     | **data type** | **details**                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `photo privacy`        | boolean    | not null, indexed, unique |
| `title`           | string    | not null, indexed, unique |
| `description` | text    | not null                  |
| `user_id`   | integer    | not null, indexed, foreign_key |
| `created_at`     | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index/ foreign_key at `user_id`

## `Sharing Table`
| **column name**     | **data type** | **details**                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `photo_title`        | string    | not null, foreign_key |
| `description`           | text    |  |
| `public or private` | boolean    | not null, true or false                 |
| `owner_id`   | integer   | not null, indexed, unique,foreign_key |
| `created_at`     | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* foreign keys are: `owner_id` <br>
* indexed at `owner_id` </ul>


## `Follower Table`
| **column name**     | **data type** | **details**                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `follower_id`        | string    | not null, indexed, foreign_key |
| `followed_id`           | string    |  not null, indexed, foreign_key|
| `created_at`     | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* foreign keys are: `follower_id, followed_id` <br>
* indexed at `followed_id, follower_id` </ul>

## `Likes Table`
| **column name**     | **data type** | **details**                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `liker_id`        | string    | not null, indexed, foreign_key |
| `liked_photo_id`           | string    |  not null, indexed, foreign_key|
| `created_at`     | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* foreign keys are: `liker_id, liked_photo_id` <br>
* indexed at `liker_id, liked_photo_id` </ul>