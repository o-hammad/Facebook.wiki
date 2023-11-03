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

## Posts Table
