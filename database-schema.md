# Schema:

## `users`
column name        |  data type      | details
-------------------|-----------------|----------------------------------------
`id`               |  integer        | not null, primary key
`username`         |  string         | not null, unique
`password_digest`  |  string         | not null
`session_token`    |  string         | 

## `albums`
column name        |  data type      | details
-------------------|-----------------|----------------------------------------
`id`               |  integer        | not null, primary key
`album_name`       |  string         | not null
`artist_id`        |  integer        | not null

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
`album_id`         |  integer        | not null

## `comments`
column name        |  data type      | details
-------------------|-----------------|----------------------------------------
`id`               |  integer        | not null, primary key
`body`             |  text           | not null
`author_id`        |  string         | not null
`song_id`          |  string         | 

## `playlists`
column name        |  data type      | details
-------------------|-----------------|----------------------------------------
`id`               |  integer        | not null, primary key
`playlist_name`    |  string         | not null, unique
