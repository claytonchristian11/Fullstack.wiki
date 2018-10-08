# Schema:

## `users`
column name        |  data type      | details
-------------------|-----------------|----------------------------------------
`id`               |  integer        | not null, primary key
`username`         |  string         | not null, unique
`password_digest`  |  string         | not null
`email`            |  string         | not null, unique, indexed
`session_token`    |  string         | not null, unique, indexed

## `albums`
column name        |  data type      | details
-------------------|-----------------|----------------------------------------
`id`               |  integer        | not null, primary key
`album_name`       |  string         | not null
`artist_id`        |  integer        | not null, indexed
`artwork_url`      |  string         | not null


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
`album_id`         |  integer        | not null, indexed

## `comments`
column name        |  data type      | details
-------------------|-----------------|----------------------------------------
`id`               |  integer        | not null, primary key
`body`             |  text           | not null
`author_id`        |  string         | not null, indexed
`song_id`          |  string         | not null, indexed

## `playlists`
column name        |  data type      | details
-------------------|-----------------|----------------------------------------
`id`               |  integer        | not null, primary key
`playlist_name`    |  string         | not null, unique
