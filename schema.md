# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
  
## `pins`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    |                                |
| `description`        | text      |                                |
| `image_file_name`    | string    | not null                       |
| `image_content_type` | string    | not null                       |
| `image_content_size` | string    | not null                       |
| `url`                | string    |                                |   
| `user_id`            | integer   | not null, indexed, foreign key |
| `board_id`           | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`
+ `board_id` references `board`
+ index on `user_id`
+ index on `board_id`
  
## `boards`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `pin_id`          | integer   | not null, indexed, foreign key | 
| `title`           | string    | not null                       |            
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `pin_id` references `pin`
+ index on `:user_id, unique: true`
+ index on `:pin_id

## `follow`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `follower_id`     | integer   | not null, indexed, foreign key |
| `following_id`    | integer   | not null, indexed, foreign key |           
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `:user_id, unique: true`
+ index on `:pin_id
+ add_index :follows, :following_id
+ add_index :follows, :follower_id
+ add_index :follows, [:following_id, :follower_id], unique: true
