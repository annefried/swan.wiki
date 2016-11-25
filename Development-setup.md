## Development environment
### Required
* Git
  * Windows: https://desktop.github.com/
  * Mac: https://mac.github.com/
  * Windows/ Mac/ Linux: https://help.github.com/articles/set-up-git/ 
* JDK8:
  * Make sure you have installed the Java Development Kit 8 and not an older version or OpenJDK.
* A Java IDE such as IntelliJ IDEA: https://www.jetbrains.com/idea/ (the Ultimate version is [free for students](https://www.jetbrains.com/student/))
* GlassFish 4.1: https://glassfish.java.net/download.html
* Postgres 9.3: follow [these instructions](/annefried/discanno/wiki/Database-setup).

### Supplementary tools
* pgAdmin3 for viewing and manipulating the database: http://www.pgadmin.org/download/
* JSONView Add-Ons for your browser:
  * Can be very handy to have well formatted JSON
  * Firefox: https://addons.mozilla.org/de/firefox/addon/jsonview/
  * Chrome: https://chrome.google.com/webstore/detail/jsonview/chklaanhfefbnpoihckbnefhakgolnmc


## First steps
* Open the SWAN project with NetBeans. Right-click the project and say "Clean and Build''.
* Restart the server (Window → Services → Servers → right click on GlassFish 4.1 → restart)
* Deploy the application: right-click on the project and press "Run". Now, the database tables will be created. Go back to the [database setup instructions](/annefried/discanno/wiki/Database-setup) in order to create your admin user.

## IDEs
### NetBeans
ToDo

### IntelliJ
ToDo Complete
https://stackoverflow.com/questions/29865172/how-to-make-idea-recognise-keywords-from-jasmine-node-js-package

### Eclipse
ToDo