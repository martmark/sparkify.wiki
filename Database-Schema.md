## `users`
| column name    | Data Type | Details |
|----------------|-----------|---------|
|id              |integer    |not null, primary key
|username        |string     |not null, unique, indexed
|password_digest |string     |not null
|session_token   |string     |not null, unique


## `artists`
| column name    | Data Type | Details |
|----------------|-----------|---------|
|id              |integer    |not null, primary key
|name            |string     |not null, indexed
|bio             |text       |
|img_url         |string     |

## `albums`
| column name    | Data Type | Details |
|----------------|-----------|---------|
|id              |integer    |not null, primary key
|title           |string     |not null, indexed
|artist_id       |integer    |not null, indexed
|genre           |string     |not null
|year            |integer    |not null
|img_url         |string     |

## `songs`
| column name    | Data Type | Details |
|----------------|-----------|---------|
|id              |integer    |not null, primary key
|title           |string     |not null, indexed
|artist_id       |integer    |not null
|album_id        |integer    |not null
|duration        |time       |not null
|song_url        |string     |not null


