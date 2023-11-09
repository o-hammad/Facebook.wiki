# Postgres Database Schema

## `users` Table
| `column_name`    |`data_type`| `details`                 |
|------------------|-----------|---------------------------|
| :id              | bigint    | not null, primary key     |
| :username        | string    | not null, indexed, unique |
| :email           | string    | not null, indexed, unique |
| :password_digest | string    | not null                  |
| :session_token   | string    | not null, indexed, unique |
| :created_at      | datetime  | not null                  |
| :updated_at      | datetime  | not null                  |

+ index on `:username`, unique: true
+ index on `:email`, unique: true
+ index on `:session_token`, unique: true
+ has_many :sent_posts, inverse_of: :poster
+ has_many :rcvd_posts, inverse_of: postee
+ has_many :friends, will create a custom query to look for userId in friend_one and friend_two columns

## `posts` Table
|`column_name`|`data_type`| `details`               |
|-------------|-----------|-------------------------|
| :id         | bigint    | not null, primary key   |
| :poster_id  | bigint    | not null, foreign_key   |
| :postee_id  | bigint    | not null, foreign_key   |
| :body       | text      | not null                |
| :created_at | datetime  | not null                |
| :updated_at | datetime  | not null                |

+ poster_id references users
+ postee_id references users
+ belongs_to :poster, inverse_of: :sent_posts
+ belongs_to :postee, inverse_of: :rcvd_posts

## `friends` Table
|`column_name`|`data_type`| `details`                      |
|-------------|-----------|--------------------------------|
| :id         | bigint    | not null, primary key          |
| :friend_one | bigint    | not null, indexed, foreign_key |
| :friend_two | bigint    | not null, indexed, foreign_key |
| :created_at | datetime  | not null                       |
| :updated_at | datetime  | not null                       |

+ index on [:friend_one, :friend_two], unique: true
+ `:friend_one` references users
+ `:friend_two` references users
