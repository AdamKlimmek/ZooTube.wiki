## **HTML**
* `GET /` `StaticPagesController#root`

## **API Endpoints**

###  **`users`**
* `GET /api/users/:userId` – show a user's profile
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
* `POST /api/videos/:videoId/comments` - make a comment
* `PATCH /api/videos/:videoId/comments/:commentId` – edit a comment
* `DELETE /api/videos/:videoId/comments/:commentId` – delete a comment