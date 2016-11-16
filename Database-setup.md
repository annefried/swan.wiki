## Setup of postgres database

Please install [PostgreSQL 9.3](http://www.postgresql.org).

>**Important**: If you choose another version than 9.3, then put the corresponding JDBC driver in the glassfish4/glassfish/lib folder: https://jdbc.postgresql.org/download.html. Before you deploy the application. If GlassFish is not able to create a connection to the database before you deploy the WebApp you will probably cause a bug in GlassFish named "invalid resource: cannot find jdbc/SWAN__pm"!

  *  For example, installation of PostgreSQL in ubuntu (also starts the service and creates the postgres user):
    ```
     sudo apt-get install postgresql-9.3
    ```


  * Configuration:
    * User: postgres
    * Password: postgres (**recommendation**: use something more clever, and adjust in WEB-INF/glassfish-resources.xml)
    * Port: 5432
    * Create a database named "swan":
      Start psql as postgres: `sudo -u postgres psql`
      Within psql, type:
      ````
      create database swan;
      ````
    * Optional: if your postgres admin user is different from postgres, create a user named "postgres"

      ````
      create user postgres with password 'postgres';
      ````
    * and grant permission to postgres user on swan database:

      ````
      grant all privileges on database swan to post
      ALTER USER postgres WITH PASSWORD 'postgres';
      ````
 
* **IMPORTANT:** When you deploy the web application for the first time, the database tables will be created automatically. So now is the time to restart your server or to deploy your WAR file. Then come back to this page and follow the instructions below.


   * To gain access create the first user (admin) by executing the following statement via psql shell or pgAdmin:

     ````
     \connect swan;
     insert into users (createdate, email, lastname, prename, password, role) values (localtimestamp, 'admin@swan.de', 'SWAN', 'Admin','-2d8bd2605ef266f054a2b774af60ffdd9534c9edec5cba71', 'admin');
      ````
   * Now you can login with the email "admin@swan.de" and "secret" as the password. With the access you can create new users and change your password. The password is hashed, so just inserting the original password would have not worked.


If you manually inserted some rows e.g. timelogging or users than you have to update the corresponding sequence tables e.g.:
ALTER SEQUENCE users_id_seq RESTART WITH 120;