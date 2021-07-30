## Database Schema for InAFLASH: <br> <br>
* InaFlash will have a Users table, Photos table, Follows table, Sharing Table, Likes table, and a join table for Sharing and Photos.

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

## `Follows Table`
| **column name**     | **data type** | **details**                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `photo_title`        | string    | not null, foreign_key |
| `description`           | text    |  |
| `public or private` | boolean    | not null, true or false                 |
| `owner_id`   | integer   | not null, indexed, unique,foreign_key |
| `created_at`     | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
<ul>
foreign keys are: `owner_id` <br>
indexed at `owner_id` </ul>


## `Sharing Table`
| **column name**     | **data type** | **details**                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `follower_id`        | string    | not null, indexed, foreign_key |
| `friends_id`           | string    | not null, indexed, foreign_key |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`     | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
<ul>
foreign keys are: `follower_id, friends_id` <br>
indexed at `follower_id, friends_id` </ul>
