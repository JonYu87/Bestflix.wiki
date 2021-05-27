# HTML
   * `GET /` `StaticPagesController#root`

# API Endpoints


### `Users`
   * `POST /api/users` - Sign up for users


### `Session`
   * `POST /api/session` - Login
   * `DELETE /api/session` - Logout


### `Videos`
   * `GET /api/videos` - For index of videos 
   * `GET /api/videos/:id` - Pull up a specific video


### `Genre`
   * `GET /api/genres` - List of all the genres
   

### `MyList`
   * `GET /api/myList` Should get a list from a specific user
   * `POST /api/myList/videoid` Allow user to add a video to their list
   * `DELETE /api/myList/videoid` Allow user to remove video from list