# Front End Routes
Components are organized as follows 
* `Root`
  * `App`
    * `NavBar`
    * `main componennt`
    * `footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/stream`
  * `SongIndex` 
    * `SongIndexItem`
* `/users/:userid`
  * `ProfileComponent` 
  * `SongIndex`
    * `SongIndexItem`
*`/songs/new`
  * `UploadSong`
*`/songs/:songid`
  * `PlaySong`





