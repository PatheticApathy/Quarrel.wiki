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

## user
The main routes used for users:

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

The UID is extracted from the URL route.
The get_id_handler is called to fetch the user from the MySQL database by UID.

## post
The main routes used for posts, arguments, and replies:

post/post/batch

Request method: GET

The string 'batch' is extracted from the URL route.
The get_random_posts_handler is called to fetch 10 random posts from the MySQL database by PID.

post/post/:id

Request method: GET

The PID is extracted from the URL route.
The get_post_handler is called to fetch the post from the MySQL database by PID.

post/post

Request method: POST

The request body is parsed using stringify_body. 
The parsed object is passed to the post_handler to handle the creation of a new post.

post/args/batch

Request method: GET

The string 'batch' is extracted from the URL route.
The get_random_args_handler is called to 10 fetch random arguments from the MySQL database by AID.

post/args/:id

Request method: GET

The AID is extracted from the URL route.
The get_arg_handler is called to fetch an argument from the MySQL database by AID.

post/args

Request method: POST

The request body is parsed using stringify_body. 
The parsed object is passed to the argument_handler to handle the creation of a new argument.

post/replies/:id

Request method: GET

The RID is extracted from the URL route.
The get_reply_handler is called to fetch a reply from the MySQL database by RID.

post/replies

Request method: POST

The request body is parsed using stringify_body.
The parsed object is passed to the reply_handler to handle the creation of a new reply.

## vote
The main routes used for votes:

vote/vote/:id

Request method: GET

The AID is extracted from the URL route.
The get_vote_handler is called to fetch the votes associated with the corresponding argument from the MySQL database by AID.

vote/vote

Request method: POST

The request body is parsed using stringify_body. 
The parsed object is passed to the vote_handler to handle the ability to vote on an argument.