# Postgres Database Schema

## Users Table
| Column Name      | Data Type | Details                   |
|------------------|-----------|---------------------------|
| :id              | bigint    | not null, primary key     |
| :username        | string    | not null, indexed, unique |
| :email           | string    | not null, indexed, unique |
| :password_digest | string    | not null                  |
| :session_token   | string    | not null, indexed, unique |
| :created_at      | datetime  | not null                  |
| :updated_at      | datetime  | not null                  |

+ index on :username, unique: true
+ index on :email, unique: true
+ index on :session_token, unique: true
+ has_many :sent_posts, inverse_of: :poster
+ has_many :rcvd_posts, inverse_of: postee

## Posts Table
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| :id         | bigint    | not null, primary key |
| :poster_id  | bigint    | not null              |
| :postee_id  | bigint    | not null              |
| :body       | text      | not null              |
| :created_at | datetime  | not null              |
| :updated_at | datetime  | not null              |

+ belongs_to :poster, inverse_of: :sent_posts
+ belongs_to :postee, inverse_of: :rcvd_posts

## 
