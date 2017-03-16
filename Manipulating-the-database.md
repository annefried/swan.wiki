## Creating a database dump
You can create a dump of the database in its current state by entering the command  
`sudo -u postgres pg_dump swan > database_dump.sql`  
The file `database_dump.sql` will then contain all of the database content.

## Resetting the database
**WARNING:** Doing this means **complete deletion of all currently stored data** (documents, users, schemes etc.). Make sure to create a database dump first (as described above) if you want to keep your data.

In certain instances, you may want to reset the SWAN database to start from a "blank slate". To do this, enter the following commands:

1. `sudo -u postgres dropdb swan`
2. `sudo -u postgres createdb swan`

The database `swan` will then be completely empty and you can restart from scratch.

## Loading a database dump
To restore an existing database dump, complete the steps described above to reset the database, then enter the following command:  
`sudo -u postgres psql swan < database_dump.sql`

The database will then be a copy of the database that the dump was created from.