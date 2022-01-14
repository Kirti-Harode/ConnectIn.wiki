## **HTML**
* `GET/StaticPagesController#root`

## **API Endpoints**
### **`users`**
* `GET/api/users/:id` - Fetch user information
* `POST/api/users` - Create a new user after sign up
* `PATCH/api/users/:id` - Update user profile
* `DELETE/api/users` - Delete user account

### **`connections`**
* `GET/api/connections` - Fetch user connections
* `POST/api/connections/:id` - Create a new connection
* `DELETE/api/connections/:id` - Delete a connection

### **`posts`**
* `GET/api/posts` - Fetch user post
* `POST/api/user/:id/posts` - Create a new post
* `PATCH/api/posts/:id` - Update user post
* `DELETE/api/posts/:id` - Delete a post

### **`comments`**
* `GET/api/comments` - Fetch comments
* `POST/api/comments` - Create a new comment
* `PATCH/api/comments/:id` - Update user comment
* `DELETE/api/comments/:id` - Delete a comment

### **`likes`**
* `POST/api/likes` - like a post
* `DELETE/api/likes/:id` - unlike a post
