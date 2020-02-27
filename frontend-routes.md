#### The components are organized as such: 
* `Root`
    * `App`
      * `NavBar`
      * (main component) 
      * `Footer`

#### The following routes will render their associated components between the `NavBar` and the `Footer`
* `/`
    * `Splash`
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
    * `SongForm`
* `/songs/:songId`
    * `SongShow`
* `/songs/:songId/edit`
    * `SongForm`