### HTML
`GET/ StaticPagesController#root`
### API Endpoints
#### `users`
`GET /api/users` _returns info about relevant users_ \
`GET /api/users/:userId` _returns info about a specific user_ \
`POST /api/users` _signs up new user_
#### `session`
`POST /api/session` _signs user in_ \
`DELETE /api/session` _signs user out_
#### `playlists`
`GET /api/playlists` _returns info about relevant playlists_ \
`GET /api/playlists/:playlistId` _returns info about a specific playlist_ \
`POST /api/playlists` _creates a new playlist_ \
`PATCH /api/playlists/:playlistId` _updates an existing playlist_ \
`DELETE /api/playlists/:playlistId` _deletes an existing playlist_
#### `artists`
`GET /api/artists` _returns info about relevant artists_ \
`GET /api/artists/:artistId` _returns info about a specific artist_
#### `albums`
`GET /api/albums` _returns info about relevant albums_ \
`GET /api/albums/:albumId` _returns info about a specific album_
#### `playlistSongs`
`POST /api/playlist_songs` _adds a song to a playlist_ \
`DELETE /api/playlist_songs/:playlist_songId` _removes a song from a playlist_
#### `follows`
`POST /api/follows` _follows an artist/album/playlist/user_ \
`DELETE /api/follows/:followId` _unfollows an artist/album/playlist/user_
\
\
[Home](https://github.com/martmark/sparkify/wiki)