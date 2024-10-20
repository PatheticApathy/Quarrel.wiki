# Quarrel Database
This doc:
 1. Walks through how to setup the database
 2. outlines the basic structure of the quarrel database
 3. gives brief overview of each table

## How to setup Database
The database scripts provided work for MySQL, but I used MariaDB. 
They are supposed to be interchangeable.

Just make sure to install one

### Linux
 Initialize database and create user that will be controlled by the API
`sudo mariadb < Dbscript.sql`

 Insert dummy data into the database
`mariadb -u qapi -p QuarrelDB < data_script.sql`

 -u: username
 -p: password required

  QuarrelDB is the name of the database

### Windows

Install mysql workbench or whatever GUI you prefer

import the script and  run Dbscript.sql and then data_script.sql

## Database structure
The structure of the database is user-centric. Almost all actions can be traced back to the user in some way.

![Quarreldb model](https://github.com/user-attachments/assets/e4f9e415-90b4-4323-ab67-672fd8218612)

## Tables
Brief overview of all current tables
Most tables are are self explanatory form the model

- Users: Has all information related to user logins
- Follows: Represents influnecer-follower relationship
- Arguments: User generated arguments
- Post: User generated post
- Replies: User generated replies
- Replies_argument: relates args to their replies
- Replies_post: relates post to their replies
- Arg_Tags: relationship between the argument and the user generated tags they mark their argument with
- Post_Tags: relationship between the post and the user generated tags they mark their post with
- Categories: Categories are maintained by the company and manually assigned to different tags


