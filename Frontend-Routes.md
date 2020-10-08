## Frontend Routes
The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/feed`
  + `videoIndex`
     + `videoIndexItem`
+ `/videos/new`
  + `videoForm`
+ `/videos/:videoId`
  + `videoShow`
+ `/video/:videoId/edit`
  + `videoForm`