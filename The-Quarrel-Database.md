# Quarrel Database
This doc:
 1. Walks through how to setup the database
 2. outlines the basic structure of the quarrel database
 3. gives brief overview of each table

## How to setup Database
The database scripts provided work for MySQL, but I used MariaDB. 
They are supposed to be interchangeable.

## Linux
 Initialize database and create user that will be controlled by the API
`sudo mariadb < Dbscript.sql`

 Insert dummy data into the database
`mariadb -u qapi -p QuarrelDB < data_script.sql`

 -u: username
 -p: password required

  QuarrelDB is the name of the database

## Windows

Install mysql workbench or whatever gui you prefer

hit the + in at the top and run Dbscript.sql and then data_script.sql

## Database structure
The structure of the database is user-centric. Almost all actions can be traced back to the user in some way.

![Quarreldb model](https://github.com/user-attachments/assets/e4f9e415-90b4-4323-ab67-672fd8218612)