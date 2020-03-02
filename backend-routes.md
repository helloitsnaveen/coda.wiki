## HTML
* `GET /StaticPagesController#root` - splash page

## API Endpoints 
### `users`
* `GET /api/users` - returns all users
* `POST /api/users` - sign up 

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out 

### `songs`
* `GET /api/songs` - returns _(filtered)_ songs 
* `GET /api/songs/:song_id` - returns specific song 
* `POST /api/songs` - create a song 
* `PATCH /api/songs/:song_id` - edit a song 
* `DELETE /api/songs/:id` - remove a song 

### `comments`
* `POST /api/songs/:song_id/comments` - add comment to song 
* `DELETE /api/songs/:song_id/comments` - remove comment from song 

