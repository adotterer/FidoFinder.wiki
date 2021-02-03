
# FRONTEND

### `GET` / 

* _logged out_: Displays `Sign up` and `Log in` buttons plus any information for curious guests about the app 
* _logged in_: Redirects to /inbox

### `GET` /login and /signup

* User authorization 

### `GET` /inbox 

* This is the landing page for all logged in users
* This displays all the user's conversations, sorted by most recent to oldest
* At the bottom is a button to /find-more-friends

### `GET` /find-more-friends

* A reel of nearby profiles that the user can interact with

### `GET` /inbox/:chatRoomId

* The conversation between users

### `GET` /users/:userId

* Another user's profile

### `GET` /users/me

* The authorized user's profile

***

# BACKEND

### `POST` /api/users

* Creates a new user profile

### `POST` /api/dogs

* Creates a new dog profile

### `POST` /api/messages

* Creates a new message

### `GET` /api/messages

* Gets all conversations relevant to the authorized user

### `GET` /api/users/find

* Finds other users near the authorized user

### `PATCH` /api/users/:id

* Updates information on a user profile

### `PATCH` /api/dogs/:id

* Updates information on a dog profile

### `DELETE` /api/dogs/:id

* Deletes dog profile

### `DELETE` /api/messages/:id

* Deletes a chat room from the database (conversation)
