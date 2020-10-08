# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `videos`
+ `GET /api/videos` - returns the 8 most recently uploaded videos
+ `GET /api/video/:id` - returns video
+ `POST /api/video` - create a video
+ `PATCH /api/video/:id` - edit a video
+ `DELETE /api/video/:id` - remove a video

### `comments`
+ `POST /api/videos/:video_id/comment` - post a comment
+ `DELETE /api/videos/:video_id/comment/:comment_id` - delete a comment

Note: comments does not include a `GET` route because we will have these routes render the `api/videos/show.json.jbuilder` view. See [Sample State](Sample-State).