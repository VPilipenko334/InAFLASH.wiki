Backend Routes

### Users
* `POST /api/users` -signs up a new user/ returns information
* `GET /api/user/:id` - returns the user's information 
* `PATCH /api/users/:id` - edits a user's information

### Session
* `POST /api/session` -logging in user, returns the current user 
* `DELETE /api/session` -signing out a user

### Photos
* `POST /api/photos` -creating a new post (posting a new photo)
* `GET /api/photos` - returns all the photos
* `GET api/photos/:id` -shows specific picture
* `PATCH /api/pictures/:id` -edit a picture
* `DELETE /api/pictures/:id` - delete a picture


### Galleries
* `GET /api/galleries` - shows all shared galleries 
* `GET /api/galleries/:id` -return a specific gallery 
* `PATCH /api/galleries/:id` -edit gallery information
* `DELETE /api/galleries/:id` - delete a gallery 


### Followers
* `POST /api/users/:user_id/follows` -follows a user 
* `DELETE /api/followers/:d` -unfollowing a user 

### Likes
* `GET /api/users/:user_id/likes` -returns all the photo that the user has liked
* `POST /api/liked_photo_id/ ` -likes a photo 
* `DELETE /api/likes/:id` -unlike a photo