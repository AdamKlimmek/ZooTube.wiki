## **HTML**
* `GET /` `StaticPagesController#root`

## **API Endpoints**

###  **`users`**
* `POST /api/users` – sign up

###  **`session`**
* `POST /api/session` – sign in
* `DELETE /api/session` – sign out

###  **`videos`**
* `GET /api/videos` – show all videos (filtered by `data/params`)
* `GET /api/videos/:videoId` – show a specific video
* `POST /api/videos` – upload a video
* `PATCH /api/videos/:videoId` – edit a video
* `PATCH /api/videos/:videoId/views` - update a video's view count
* `DELETE /api/videos/:videoId` – delete a video

###  **`likes`**
* `POST /api/likes` – like/dislike a video
* `PATCH /api/likes/:likeId` - edit a like/dislike
* `DELETE /api/likes/:likeId` – remove a like/dislike

###  **`comments`**
* `GET /api/comments/:commentId` - retrieve a specific comment
* `POST /api/comments` - make a comment
* `PATCH /api/comments/:commentId` – edit a comment
* `DELETE /api/comments/:commentId` – delete a comment