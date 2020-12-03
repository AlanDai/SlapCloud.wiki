## users
+ `GET /api/users` - returns relevant users (filtered by `data`/`params`) for the search function 
+ `POST /api/users` - sign up
+ `GET /api/users/:id` - returns specified user profile
+ `PATCH /api/users/:id` - edits user information

## session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

## slaps
+ `GET /api/slaps` - returns relevant songs (filtered by `data`/`params`) for the search function
+ `POST /api/slaps` - creates new slap
+ `GET /api/slaps/:id` - returns a specific song
+ `PATCH /api/slaps/:id` - edits a specific song's information
+ `DELETE /api/slaps/:id` - deletes a specific song

## albums
+ `GET /api/albums` - returns relevant albums (filtered by `data`/`params`) for the search function
+ `POST /api/albums`- creates new album
+ `GET /api/albums/:id` - returns a specific album
+ `PATCH /api/albums/:id` - edits a specific album's information (e.g. adding a song to an album)
+ `DELETE /api/albums/:id` - deletes a specific album

## playlist
+ `GET /api/playlist` - returns relevant playlist (filtered by `data`/`params`) for the search function
+ `POST /api/playlist`- creates new playlist
+ `GET /api/playlist/:id` - returns a specific playlist
+ `PATCH /api/playlist/:id` - edits a specific playlist's information (e.g. adding a song to an playlist)
+ `DELETE /api/playlist/:id` - deletes a specific playlist

## likes
+ `POST /api/slaps/:id/likes` - like a slap
+ `DELETE /api/slaps/:id/likes` - unlike a slap

## shares
+ `POST /api/slaps/:song_id/shares` - shares a slap
+ `DELETE /api/slaps/:song_id/shares` - unshares a slap

## comments
+ `GET /api/slaps/:song_id/comments` - returns all comments of a specified song
+ `POST /api/slaps/:song_id/comments` - creates a new comment
+ `GET /api/slaps/:song_id/comments/:id` - returns a specified comment and all child comments
+ `PATCH /api/slaps/:song_id/comments/:id` - edits a specified comment
+ `DELETE /api/slaps/:song_id/comments/:id` - deletes a specified comment