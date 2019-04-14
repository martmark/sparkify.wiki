## users
| column name    | Data Type | Details |
|----------------|-----------|---------|
|id              |integer    |not null, primary key
|username        |string     |not null, unique, indexed
|password_digest |string     |not null
|session_token   |string     |not null, unique
|----------------|-----------|---------|

## artists
| column name    | Data Type | Details |
|----------------|-----------|---------|
|id              |integer    |not null, primary key
|username        |string     |not null, unique, indexed
|password_digest |string     |not null
|session_token   |string     |not null, unique
|----------------|-----------|---------|