## **`users`**

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## **`videos`**

| column name   | data type | details                        |
|:--------------|:---------:|:-------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `description` | text      |                                |
| `uploader_id` | integer   | not null, indexed, foreign key |
| `views`       | integer   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `uploader_id` references `users`
* index on `uploader_id`

## **`likes`**

| column name   | data type | details                        |
|:--------------|:---------:|:-------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `video_id`    | integer   | not null, indexed, foreign key |
| `liked`       | boolean   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `user_id` references `users`
* `video_id` references `videos`
* index on `[:video_id, :user_id], unique: true`

## **`comments`**

| column name   | data type | details                        |
|:--------------|:---------:|:-------------------------------|
| `id`          | integer   | not null, primary key          |
| `body`        | text      | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |
| `video_id`    | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `user_id` references `users`
* `video_id` references `videos`
* index on `user_id`
* index on `video_id`