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
| `pin_url`            | string    | not null                       |
| `website_url`        | string    |                                |   
| `user_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`
+ index on `user_id`

  
## `boards`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `title`           | string    | not null                       |            
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ index on `:user_id, unique: true`

## `joinsPinsAndBoards`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `pin_id`          | integer   | not null, indexed, foreign key |
| `board_id`        | integer   | not null, indexed, foreign key |           
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ add_index :follows, :pin_id
+ add_index :follows, :board_id

## `follows`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `following_type
| `following_id`    | integer   | not null, indexed, foreign key |
| `user_id`         | integer   | not null, indexed, foreign key |           
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `:following_id
+ index on `:follower_id
following type and followingid are polymorphic association
+ add_index :follows, [:following_id, :following_type, :user_id], unique: true
