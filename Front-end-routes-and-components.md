# Front End Routes
Components are organized as follows 
* `Root`
  * `App`
    * `NavBar`
    * main component
    * `footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/stream`
  * `SongIndex` 
    * `SongIndexItem`
* `/users/:userId`
  * `ProfileComponent` 
  * `SongIndex`
    * `SongIndexItem`
* `/songs/new`
  * `UploadSong`
* `/songs/:songId`
  * `PlaySong`





