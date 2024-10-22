# QAPI
## app.ts
The main entry point of the API.

Initializes the HTTP server, connects to the MySQL database.

The connection to the database might need to be edited depending on your database's credentials.

    const pool = createPool({
        host: 'localhost',
        user: 'root',
        password: 'password',
        database: 'database'
    });

Takes in a route request and directs to the appropriate route function. 

Example:

    const route: string[] = req.url!.split('/');
        switch (route[1]) {
          case 'user':
              //get user or add user
              user_routes(req, res, route, mysql);
              break

## helper.ts
This file contains a helper function to parse the body of incoming requests.

## models.d.ts
This file contains the schema or data models that map to the MySQL tables in the database.

Example:

    interface User {
        UID: number,
        Username: string,
        Password: string,
        Follow_count: number
    }

## routes
The routes folder defines the API routes and connects them to the appropriate handler functions.

### routes.ts
This file exports all the routes from the following files for use in the rest of the folders.

Example:

    export * from './user';

### user.ts
This file exports all the routes from the following files for use in the rest of the folders.

Example:

    export * from './user';

## handlers
The handlers folder contains functions that process incoming requests to send them to the appropriate SQL function.

### handlers.ts
This file exports all the handlers from the following files for use in the rest of the folders.

Example:

    export * from './user';

### user.ts
This file exports all the routes from the following files for use in the rest of the folders.

Example:

    export * from './user';

## sql
The sql folder contains functions that perform SQL queries or scripts to interact with the database.

### sql.ts
This file exports all the sql functions from the following files for use in the rest of the folders.

Example:

    export * from './user';

### user.ts
This file exports all the routes from the following files for use in the rest of the folders.

Example:

    export * from './user';