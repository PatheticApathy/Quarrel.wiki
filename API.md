# QAPI
## app.ts
The main entry point of the API.

Initializes the HTTP server, connects to the MySQL database.

The connection to the database might need to be edited depending on your database's credentials.

Takes in a route request and directs to the appropriate route function. 

## helper.ts
This file contains a helper function to parse the body of incoming requests.

## models.d.ts
This file contains the schema or data models that map to the MySQL tables in the database.

## routes
The routes folder defines the API routes and connects them to the appropriate handler functions.

### routes.ts
This file exports all the routes from the following files for use in the rest of the folders.

### user.ts
This file defines the user-related routes.

The main function takes in the route and directs to one of the following cases:

/user/signup

Request method: POST

Handles user signup. It receives the user data, hashes the password, and then calls the handler to add the user to the database.
The request body is parsed using stringify_body.
The password is hashed using bcrypt and a pre-defined salt.
The add_user_handler is called to insert the user data into the MySQL database.

/user/login

Request method: POST

Handles user login by checking the provided credentials.
The request body is parsed using stringify_body.
The provided password is hashed using bcrypt with the same salt.
The post_login_request_handler is called to verify the user credentials in the database.

/user/find/:id

Request method: GET

Retrieves a user by their ID.
The ID is extracted from the URL route.
The get_id_handler is called to fetch the user from the MySQL database by ID.

Error Handling

For all POST routes, if there’s an error parsing the request body, the server responds with a 500 error and a message indicating the issue.
If the user navigates to an unsupported or invalid route, a 404 error is returned.

### post.ts
This file defines the post, arguments, and reply related routes.

The main function takes in the route and directs to one of the following cases:

/post/batch

Request method: GET

The string 'batch' is extracted from the URL route.
The get_random_posts_handler is called to fetch the random posts from the MySQL database by ID.

/post/:id

Request method: GET

The ID is extracted from the URL route.
The get_post_handler is called to fetch the post from the MySQL database by ID.

/post

Request method: POST

/args/batch

Request method: GET

/args/:id

Request method: GET

/args

Request method: POST

/replies/:id

Request method: GET

/replies

Request method: POST

### vote.ts
This file defines the vote related routes.

The main function takes in the route and directs to one of the following cases:

/vote/:id

Request method: GET

/vote

Request method: POST

## handlers
The handlers folder contains functions that process incoming requests to send them to the appropriate SQL function.

### handlers.ts
This file exports all the handlers from the following files for use in the rest of the folders.

### users.ts



### post.ts



### vote.ts



## sql
The sql folder contains functions that perform SQL queries or scripts to interact with the database.

### sql.ts
This file exports all the sql functions from the following files for use in the rest of the folders.

### user.ts



### post.ts



### vote.ts


