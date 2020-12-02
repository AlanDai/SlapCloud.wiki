# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
| `bio`             | text      |                           |
| `location`        | string    |                           |
| `profile_pic_url` | string    |                           |
| `cover_pic_url`   | string    |                           |
| `display_name`    | string    | not null, indexed, unique |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ index on `display_name, unique: true`

## `follows`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `follower_id` | integer   | not null, indexed, foreign key |
| `followee_id` | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

+ `follower_id` references `users`
+ `followee_id` references `users`
+ index on `follower_id`
+ index on `followee_id`

## `slaps`
| column name   | data type | details                   |
|---------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `uploader_id` | string    | not null, indexed, unique |
| `path_url`    | string    | not null                  |
| `name`        | string    | not null                  |
| `description` | string    |                           |
| `num_listens` | integer   | not null                  |
| `num_likes`   | integer   | not null                  |
| `num_shares`  | integer   | not null                  |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |

+ `uploader_id` references `users`
+ index on `uploader_id`

## `albums`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `song_id`     | integer   | not null, indexed, foreign key |
| `author_id`   | integer   | not null, indexed, foreign key |
| `title`       | string    | not null                       |
| `description` | string    |                                |
| `order`       | integer   | not null                       |
| `num_likes`   | integer   | not null                       |
| `num_shares`  | integer   | not null                       |
| `created_at`  | datetime  | not null                       |
| `uploaded_at` | datetime  | not null                       |

+ `song_id` references `slaps`
+ `author_id` references `users`
+ index on `song_id`
+ index on `author_id`

## `playlists`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `song_id`     | integer   | not null, indexed, foreign key |
| `author_id`   | integer   | not null, indexed, foreign key |
| `title`       | string    | not null                       |
| `description` | string    |                                |
| `order`       | integer   | not null                       |
| `num_likes`   | integer   | not null                       |
| `num_shares`  | integer   | not null                       |
| `created_at`  | datetime  | not null                       |
| `uploaded_at` | datetime  | not null                       |

+ `song_id` references `slaps`
+ `author_id` references `users`
+ index on `song_id`
+ index on `author_id`

## `likes`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `song_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

+ `user_id` references `users`
+ `song_id` references `slaps`
+ index on `[:user_id, :song_id], unique: true`

## `shares`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `song_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

+ `user_id` references `users`
+ `song_id` references `slaps`
+ index on `[:user_id, :song_id], unique: true`

## `comments`
| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `commenter_id` | integer   | not null, indexed, foreign key |
| `song_id`      | integer   | not null, indexed, foreign key |
| `parent_id`    | integer   | not null, indexed, foreign key |
| `timestamp`    | integer   | not null                       |
| `body`         | string    |                                |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

+ `commenter_id` references `users`
+ `song_id` references `slaps`
+ `parent_id` references `comments`
+ index on `commenter_id`
+ index on `song_id`
+ index on `parent_id`