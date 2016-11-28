## Software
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


## Setup instructions
The following instructions are for Ubuntu 16.04. If you are using a different version of Ubuntu, some steps might be different. If you are using a different operating system, most steps are likely going to be radically different.
### Installing git
If you have not installed git already, you can do so by opening a terminal and entering the following command:
```
sudo apt install git
```

### Cloning the repository
After [generating an SSH key](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/), you can clone the repository by typing:
```
git clone git@github.com:annefried/swan.git
```


### Installing Java JDK 8
Execute the following commands:
```
sudo add-apt-repository ppa:webupd8team/java
sudo apt update
sudo apt install oracle-java8-installer 
```
Then follow the instructions in the installer.

### Installing a Java IDE
Download and install a Java IDE of your choice. We suggest [IntelliJ IDEA Ultimate](https://www.jetbrains.com/idea/) (it's [free for students](https://www.jetbrains.com/student/)); the following instructions assume that you are using IDEA and may differ for other IDEs.


### Installing GlassFish
Download GlassFish 4 (**Java EE 7 Full Platform**) from the [GlassFish website](https://glassfish.java.net/download.html) and unzip the files in a location of your choice (e.g. `/opt/`).


### Installing and setting up PostgreSQL
Install PostgreSQL 9.5:
```
sudo apt install postgresql-9.5
```
Start PostgreSQL as user "postgres" by typing:
```
sudo -u postgres psql
```
Within psql, create the swan database and grant the necessary privileges to postgres:
```
create database swan;
grant all privileges on database swan to postgres;
ALTER USER postgres WITH PASSWORD 'postgres';
```


### Setting up SWAN in IDEA
When booting up IDEA, select "Import Project" and choose the SWAN directory.

When asked whether to import the project from an external model, choose "Maven".

When asked to choose an SDK, choose "JDK" and select the Java JDK installation path (usually `/usr/lib/jvm/java-8-oracle/`). Otherwise, leave all defaults.

After having imported the project, go to "Run" → "Edit configurations" and add a new configuration (GlassFish Server). In the "Server" tab, insert the following values:
* **Application Server:** Navigate to GlassFish installation directory (/opt/glassfish4)
* **Open Browser (URL):** `http://localhost:8080/swan/`
* **Server Domain:** `domain1`
* **Before launch:** Add entry "Build 'swan.war' artifact"

In the "Deployment" tab, add → "Artifact..." → swan:war

Apart from these, leave all default values. (If the dialog says "Not suited for debugging", you can press the button that says "fix".)

Press OK and run this configuration. Your browser should start, displaying the SWAN signin page (`http://localhost:8080/swan/signin.html`)

### Creating the SWAN admin user
In order to be able to log in to SWAN, you must create an admin user. In order to do this, start up `psql` after deploying SWAN for the first time, and execute the following statements:
```
\connect swan;
insert into users (createdate, email, lastname, prename, password, role) values (localtimestamp, 'admin@swan.de', 'SWAN', 'Admin','-2d8bd2605ef266f054a2b774af60ffdd9534c9edec5cba71', 'admin');
```
After redeploying, you will be able to login with the email "admin@swan.de" and "secret" as the password. With the access you can create new users and change your password. (The password is hashed, so just inserting the original password would have not worked.)

## IDEs
### NetBeans
* Open the SWAN project with NetBeans. Right-click the project and say "Clean and Build''.
* Restart the server (Window → Services → Servers → right click on GlassFish 4.1 → restart)
* Deploy the application: right-click on the project and press "Run". Now, the database tables will be created. Go back to the [database setup instructions](/annefried/discanno/wiki/Database-setup) in order to create your admin user.

### IntelliJ
ToDo Complete
https://stackoverflow.com/questions/29865172/how-to-make-idea-recognise-keywords-from-jasmine-node-js-package

### Eclipse
ToDo