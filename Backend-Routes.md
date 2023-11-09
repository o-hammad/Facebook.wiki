## HTML
  - `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

# `users`

  - `POST /api/users` - creates a new user
  - `DELETE /api/users/:id` - deletes a users profile 

# `session`

  - `GET /api/session` - restore session
  - `POST /api/session` - log in
  - `DELETE /api/session` - log out

# `posts`

  - `GET api/posts` - gets posts for a certain user (both poster and postee)
  - `POST api/posts` - creates a post
  - `PATCH api/posts/:post_id` - updates a post using the postId
  - `DELETE api/posts/:post_id` - deletes a post

# `friends`

  - `GET api/friends` - gets all the friends for a specified user
  - `POST api/friends` - creates a friendship
  - `DELETE api/friends/:freind_id` - deletes a friendship
