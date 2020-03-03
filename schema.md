# Database Schema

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

## `photos`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null, indexed              |
| `caption`            | string    | not null                       |
| `id`                 | integer   | not null, primary key          |
| `user_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
+ `user_id` references `users`
+ index on `user_id`
+ index on `title`

## `comments`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `body`               | string    | not null                       |
| `user_id`            | integer   | not null, indexed, foreign key |
| `photo_id`           | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
+ `user_id` references `users`
+ `photo_id` references `photos`
+ index on `user_id`
+ index on `photo_id`

## `photo_albums`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `user_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
+ `user_id` references `users`
+ index on `user_id`

## `album_inclusions`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `album_id`           | integer   | not null, indexed, foreign key |
| `photo_id`           | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
+ `album_id` references `albums`  
+ `photo_id` references `photos`
+ index on `[:album_id, :photo_id], unique: true`

## `tags`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null, indexed              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
+ index on `name, unique: true`

## `tagged_items`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `tag_id`             | integer   | not null, indexed, foreign key |
| `item_id`            | integer   | not null, indexed, foreign key |
| `item_type`          | string    | not null, indexed              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
+ `tag_id` references `tags`  
+ `item_id` polymorphic reference to `item_type`
+ index on `[:tag_id, :item_id, :item_type], unique: true`
