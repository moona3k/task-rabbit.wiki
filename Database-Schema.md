# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `fname`           | string    | not null                  |
| `lname`           | string    | not null                  |
| `email`           | string    | not null, indexed, unique |         
| `zipcode`         | integer   | not null                  |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `session_token, unique: true`
  
## `taskers`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `hourly_rate`        | float     | not null                       |
| `bio_description`    | text      | not null                       |
| `specialty_skill`    | string    | not null                       |
| `vehicle_type`       | string    | not null                       |
| `image_url`          | string    | not null                       |
| `rating_status`      | string    | not null                       |
| `user_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`
+ `task_id` references `tasks`
+ index on `user_id`
  
## `tasks`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `category`        | string    | not null                       |
| `location`        | string    | not null                       |
| `description`     | text      | not null                       |
| `estimatated_time`| string    | not null                       |
| `vehicle_req`     | string    | not null                       |
| `complete`        | boolean   | not null                       |
| `user_id`         | integer   | not null, indexed, foreign key |
| `tasker_id`       | integer   | not null, indexed, foreign key |       
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `tasker_id` references `taskers`

## `reviews`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `title`           | string    | not null                       |
| `body`            | string    | not null                       |
| `rating`          | integer   | not null                       |
| `author_id`       | integer   | not null, indexed, foreign key |
| `tasker_id`       | integer   | not null, indexed, foreign key |       
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `author_id` references `users`  
+ `tasker_id` references `taskers`
+ index on `[:user_id, :tasker_id], unique: true`
+ index on `:user_id, unique: true`