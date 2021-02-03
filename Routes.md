
# FRONTEND

### `GET` / 

* _logged out_: Displays `Sign up` and `Log in` buttons plus any information for curious guests about the app 
* _logged in_: Redirects to /inbox

### `GET` /login and /signup

* User authorization 

### `GET` /inbox 

* This is the landing page for all logged in users
* This displays all the user's conversations, sorted by most recent to oldest
* At the bottom is a button to /find-my-friend

### `GET` /find-my-friend

* A reel of nearby profiles that the user can interact with

### `GET` /inbox/:chatRoomId

* The conversation between users

***

# BACKEND