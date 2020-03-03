## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + `Content`
    + `Footer`

`App`, will render the following components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/photofeed`
  + `PhotoIndex`
    + `PhotoIndexItem`
+ `/albumfeed`
  + `AlbumIndex`
    + `AlbumIndexItem`
+ `/users/:userId`
  + `ProfileComponent`
  + `PhotoIndex`
    + `PhotoIndexItem`
  + `AlbumIndex`
    + `AlbumIndexItem`
+ `/photos/:photoId`
  + `PhotoShow`
+ `/albums/:albumId`
  + `AlbumShow`