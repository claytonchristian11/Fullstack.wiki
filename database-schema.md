# Schema:

## `users`
column name        |  data type      | details
-------------------|-----------------|----------------------------------------
`id`               |  integer        | not null, primary key
`username`         |  string         | not null, unique
`password_digest`  |  string         | not null
`email`            |  string         | not null, unique, indexed
`session_token`    |  string         | not null, unique, indexed
* index on `username: unique: true`
* index on `session_token: unique: true`

## `albums`
column name        |  data type      | details
-------------------|-----------------|----------------------------------------
`id`               |  integer        | not null, primary key
`album_name`       |  string         | not null
`artist_id`        |  integer        | not null, indexed, foreign key
`artwork_url`      |  string         | not null
* `artist_id` references `artists`
* index on `artist_id`

## `artists`
column name        |  data type      | details
-------------------|-----------------|----------------------------------------
`id`               |  integer        | not null, primary key
`artist_name`      |  string         | not null

## `songs`
column name        |  data type      | details
-------------------|-----------------|----------------------------------------
`id`               |  integer        | not null, primary key
`song_name`        |  string         | not null
`audio_url`        |  string         | not null
`album_id`         |  integer        | not null, indexed, foreign key
* `album_id` references `albums`
* index on `album_id`

## `comments`
column name        |  data type      | details
-------------------|-----------------|----------------------------------------
`id`               |  integer        | not null, primary key
`body`             |  text           | not null
`author_id`        |  string         | not null, indexed, foreign key
`song_id`          |  string         | not null, indexed, foreign key
* `song_id` references `songs`
* `author_id` references `users`
* index on `song_id`
* index on `author_id`

## `playlists`
column name        |  data type      | details
-------------------|-----------------|----------------------------------------
`id`               |  integer        | not null, primary key
`playlist_name`    |  string         | not null, unique
