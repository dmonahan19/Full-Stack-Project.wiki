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

+ add_index :users, `email, unique: true`
+ add_index :users,`session_token, unique: true`

## `Items`
| column name          | data type | details                |
|:---------------------|:---------:|:-----------------------|
| `id`                 | integer   | not null, primary key  |        
| `image_url`          | string    | not null, indexed      |
| `website_url`        | integer   |                        |
| `created_at`         | datetime  | not null               |       
| `updated_at`         | datetime  | not null               |        

+ add_index :items, `image_url`

## `pins`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    |                                |
| `description`        | text      |                                |  
| `item_id`            | integer   | not null, indexed, foreign key |
| `board_id`           | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`
+ add_index :pins, `item_id`
+ add_index :pins, `board_id`
  
## `boards`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `title`           | string    | not null                       |           
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ add_index :boards,`:user_id`

## `user_boards`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `user_id`         | integer   | not null, indexed, foreign key |
| `board_id`        | integer   | not null, indexed, foreign key |           
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `user`  
+ `board_id` references `boards`  
+ add_index :user_boards, :user_id
+ add_index :user_boards, :board_id

## `follows`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `following_type`  | string    | not null, indexed              |
| `following_id`    | integer   | not null, indexed, foreign key |
| `user_id`         | integer   | not null, indexed, foreign key |           
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`
+ add_index :follows, :user_id
+ following_type and following_id are polymorphic association
+ add_index :follows, [:following_id, :following_type, :user_id], unique: true
