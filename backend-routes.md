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

### `photos`
+ `GET /api/photos` - returns relevant photos (filtered by `data`/`params`)
+ `GET /api/photos/:id` - returns photo
+ `POST /api/photos` - creates a photo
+ `PATCH /api/photos/:id` - edit a photo
+ `DELETE /api/photos/:id` - remove a photo

### `albums`
+ `GET /api/albums` - returns relevant albums (filtered by `data`/`params`)
+ `GET /api/albums/:id` - returns album
+ `POST /api/albums` - creates a album
+ `PATCH /api/albums/:id` - edit a album
+ `DELETE /api/albums/:id` - remove a album

### `tags`
+ `POST /api/chirps/:chirp_id/tags` - add a tag to database
+ `DELETE /api/chirps/:chirp_id/tags` - remove a tag from database