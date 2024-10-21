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

## handlers
The handlers folder contains functions that process incoming requests to send them to the appropriate SQL function.

## sql
The sql folder contains functions that perform SQL queries or scripts to interact with the database.