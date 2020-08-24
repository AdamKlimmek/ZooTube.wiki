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
* `POST /api/videos/:videoId/likes` – like/dislike a video
* `DELETE /api/videos/:videoId/likes` – remove a like/dislike on a video

###  **`comments`**
* `POST /api/videos/:videoId/comments` - make a comment
* `PATCH /api/videos/:videoId/comments/:commentId` – edit a comment
* `DELETE /api/videos/:videoId/comments/:commentId` – delete a comment