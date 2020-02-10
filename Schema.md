## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique | 
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `channels` (or, conversations and have a column type for the type of conversation: channel or dm, group or private)

## `messages` (maybe, maybe it can be an association to another table`)

## `Join table for channel/users` 
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `channel_id`      | integer   | not null                  |
| `user_id`         | integer   | not null                  | 

+ index on `[channel_id, user_id], unique: true`

