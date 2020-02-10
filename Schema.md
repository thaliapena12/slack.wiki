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
| `joined_channels` | array     |                           |
| `joined_dms`      | array     |                           |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `channels` (or, conversations and have a column type for the type of conversation: channel or dm, group or private)
| column name       | data type | details                               |
|:------------------|:---------:|:--------------------------------------|
| `id`              | integer   | not null, primary key                 |
| `name`            | string    | not null                              | 
| `description`     | string    |                                       | 
| `access_type`     | string    | not null, public (default) or private | 
| `created_by`      | objectId  | not null                              |
| `channel_members` | array     |                                       |        

+ index on `created_by, unique: true`
+ index on `name, unique: true`

## `dms` (or, conversations and have a column type for the type of conversation: channel or dm, group or private)
| column name       | data type | details                               |
|:------------------|:---------:|:--------------------------------------|
| `id`              | integer   | not null, primary key                 |
| `name`            | string    | not null                              | 
| `created_by`      | integer   | not null, indexed, unique             |
| `dm_members`      | array     |                                       |

+ index on `created_by, unique: true`
+ index on `name, unique: true`

## `channel_members`
| column name       | data type | details                               |
|:------------------|:---------:|:--------------------------------------|
| `id`              | integer   | not null, primary key                 |
| `channel_id`      | integer   | not null, indexed                     | 
| `user_id`         | integer   | not null, indexed                     | 
| `user_type`       | string    | not null, admin or member             | 
        
+ index on `channel_id`
+ index on `user_id`

## `messages` (maybe, maybe it can be an association to another table`)
| column name       | data type | details                               |
|:------------------|:---------:|:--------------------------------------|
| `id`              | integer   | not null, primary key                 |
| `channel_id`      | integer   | not null, indexed                     | 
| `author_id`       | integer   | not null, indexed                     |
| `body`            | string    | not null                              | 

+ index on `channel_id`
+ index on `author_id`

## `Join table for channel/users` 
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `channel_id`      | integer   | not null                  |
| `user_id`         | integer   | not null                  | 

+ index on `[channel_id, user_id], unique: true`

## `Join table for channel/messages` 
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `channel_id`      | integer   | not null                  |
| `message_id`      | integer   | not null                  | 

+ index on `[channel_id, user_id], unique: true`

## `Join table for channel/users/messages` 
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `channel_id`      | integer   | not null                  |
| `user_id`         | integer   | not null                  |
| `message_id`      | integer   | not null                  | 

+ index on `[channel_id, user_id], unique: true` 
