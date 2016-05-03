## DiscAnno installation instructions

Set-up instructions on Linux.

* **STEP 1**: Install the [Glassfish server] (https://glassfish.java.net).
  * Make sure that Glassfish is using Java 8 by setting JAVA_HOME appropriately.

* **STEP 2**: Install postgres and create the discanno database following [these instructions](/annefried/discanno/wiki/Database-setup).
* **STEP 3**: Deploy the DiscAnno web application on your Glassfish server.
  * Go to the installation directory of your Glassfish server and type the following.

    `<glassfish-install-dir>/bin/asadmin deploy /tmp/discanno.war`

  * Optional: if you want to update your installation, you might have to undeploy an existing installation first:

    `<glassfish-install-dir>/bin/asadmin undeploy discanno`

* **STEP 4***: Go back to the [database setup instructions](/annefried/discanno/wiki/Database-setup) and create your first admin user. Now you can go to <your-domain>:8080/discanno and log in as Now you can login using the email "admin@discanno.de" and "secret" as the password.