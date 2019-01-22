# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information 
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `Pin`
+ `GET /api/pins` - returns relevant pins (filtered by `data`/`params`)
+ `GET /api/pins/:id` - returns pin
+ `POST /api/pins` - creates a pin
+ `PATCH /api/pins/:id` - edit a pin
+ `DELETE /api/pin/:id` - remove a pin

### `Board`
+ `GET /api/boards` - returns relevant board (filtered by `data`/`params`)
+ `GET /api/boards/:id` - returns board
+ `POST /api/boards` - creates a board
+ `PATCH /api/boards/:id` - edit a board
+ `DELETE /api/boards/:id` - remove a board


### `Follow`(not sure about how exactly to do this one)
+ `POST /api/:following_id/follows/:following_type` - like a board/user
+ `DELETE /api/:following_id/follows/:following_type` - unlike a board/user
