# Backend Routes

## HTML 
`GET api/StaticPagesController#root`

## API Endpoints
### `users`
* `GET api/users` - returns information of music stream for user
* `POST api/users` - sign up 
### `session`
* `POST api/session` - sign in
* `DELETE api/session` - sign out
### `songs`
* `GET api/songs` - returns relevant songs, search by name, album, or artist
* `GET api/songs/:id` - returns song
* `POST api/songs` - create song
* `DELETE api/songs/:id` - delete song
### `comments`
* `GET api/comments/:id` - returns comment
* `POST api/comments` - create comment
* `DELETE api/comments/:id` - delete comment
### `playlists`
* `GET api/playlists/:id` - returns playlist
* `POST api/playlists/:id` - add song to playlist
* `POST api/playlists` - create playlist
* `DELETE api/playlists/:id` - remove song from playlist

