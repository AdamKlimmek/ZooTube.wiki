* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * `SideMenu`
  * `VideoIndex`
    * `VideoIndexItem`

* `/signup`
  * `SessionForm`

* `/login`
  * `SessionForm`

* `/users/:userId`
  * `UserShow`
  * `VideoIndex`
    * `VideoIndexItem`

* `/videos/new`
  * `VideoForm`

* `/videos/:videoId`
  * `VideoShow`
    * `LikeComponent`
    * `CommentIndex`
      * `CommentForm`
      * `CommentIndexItem`
  * `VideoSidePanel`

* `/videos/:videoId/edit`
  * `VideoForm`

* `/results`
  * `SearchIndex`
    * `SearchIndexItem`