# Postgres Database Schema

## `users`

| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `username`        |  string   | not null, indexed, unique |
| `email`           |  string   | not null, indexed, unique |
| `password_digest` |  string   | not null                  |
| `session_token`   |  string   | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`

## `videos`

| column name  | data type | details                        |
| :----------- | :-------: | :----------------------------- |
| `id`         |  integer  | not null, primary key          |
| `title`      |  string   | not null, indexed, unique      |
| `video`      |  string   | not null                       |
| `uploader_id`|  integer  | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `uploader_id` references `users`
- index on `title, unique: true`
- index on `uploader_id`

## `likes_plus_dislikes`

| column name  | data type | details                        |
| :----------- | :-------: | :----------------------------- |
| `id`         |  integer  | not null, primary key          |
| `user_id`    |  integer  | not null, indexed, foreign key |
| `video_id`   |  integer  | not null, indexed, foreign key |
| `is_like`    |  boolean  | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `user_id` references `users`
- `video_id` references `videos`
- index on `[:video_id, :user_id], unique: true`

// We don't need a separate index for `video_id` or `user_id` because the first index adds it for us.

## `comments`

| column name  | data type | details                        |
| :----------- | :-------: | :----------------------------- |
| `id`         |  integer  | not null, primary key          |
| `user_id`    |  integer  | not null, indexed, foreign key |
| `video_id`   |  integer  | not null, indexed, foreign key |
| `comment_txt`|  string   | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `user_id` references `users`
- `video_id` references `videos`
- index on `[:video_id, :user_id], unique: true`

// We don't need a separate index for `video_id` or `user_id` because the first index adds it for us.