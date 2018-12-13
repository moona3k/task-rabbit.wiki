# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/user/:id` - returns user information
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `tasker`
+ `GET /api/taskers` - returns all available taskers information
+ `GET /api/taskers/:id` - returns single tasker information

### `task`
+ `GET /api/tasks` - returns all tasks that belong to user
+ `GET /api/tasks/:id` - returns single task
+ `POST /api/tasks` - create new task
+ `PATCH /api/task/:id` - updates task information
+ `DELETE /api/task/:id` - removes task
