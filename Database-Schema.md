### `users`
| column name    | data type | details |
|----------------|-----------|---------|
|id              |integer    |not null, primary key
|username        |string     |not null, unique, indexed
|password_digest |string     |not null
|session_token   |string     |not null, unique


### `artists`
| column name    | data type | details |
|----------------|-----------|---------|
|id              |integer    |not null, primary key
|name            |string     |not null, indexed
|bio             |text       |
|img_url         |string     |

### `albums`
| column name    | data type | details |
|----------------|-----------|---------|
|id              |integer    |not null, primary key
|title           |string     |not null, indexed
|artist_id       |integer    |not null, indexed
|genre           |string     |not null
|year            |integer    |not null
|img_url         |string     |

### `songs`
| column name    | data type | details |
|----------------|-----------|---------|
|id              |integer    |not null, primary key
|title           |string     |not null, indexed
|artist_id       |integer    |not null
|album_id        |integer    |not null
|duration        |time       |not null
|song_url        |string     |not null

### `playlists`
| column name    | data type | details |
|----------------|-----------|---------|
|id              |integer    |not null, primary key
|user_id         |integer    |not null, indexed
|description     |text       |

### `playlist_songs`
| column name    | data type | details |
|----------------|-----------|---------|
|id              |integer    |not null, primary key
|playlist_id     |integer    |not null
|song_id         |integer    |not null

### `follows`
| column name    | data type | details |
|----------------|-----------|---------|
|id              |integer    |not null, primary key
|user_id         |integer    |not null
|followable_type |string     |not null
|followable_id   |integer    |not null

[Home](https://github.com/martmark/sparkify/wiki)