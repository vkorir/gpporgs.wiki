# Table of Contents

* [Introduction](#introduction)
* [What You Need](#what-you-need)
* [Initial Set Up](#initial-set-up)
* [Install on Server](#install-on-server)


# Introduction
This is a quick and easy way to start developing GPPORGS using java, maven, and git on Mac. It uses maven's embedded-tomcat server and mysql database.

# What You Need
* A Mac or Windows PC running Windows 10 with admin permission
* [[JDK 8|http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html]]
* [[Maven 3.6+|http://maven.apache.org/download.cgi]]
* [[Git 2.20+|http://git-scm.com/downloads]]
* [[Node v11.9+|https://nodejs.org]]
* [[MySQL v5.7+|https://dev.mysql.com/doc/mysql-osx-excerpt/5.7/en/osx-installation-pkg.html]]

For mac users, it may be easiest to use [[brew|https://brew.sh]] to install the dependencies. 
```
$ brew install maven
$ brew install node
$ brew install git
$ brew install mysql
```

# Initial Set Up
1. Set JAVA_HOME variable to point to your jdk, and add maven to your PATH.

**Mac OSX**:
```
  (change below as needed and add in ~/.bash_profile)
  export JAVA_HOME=`/usr/libexec/java_home -v 1.8`
  export PATH="/usr/local/maven-3.3.9/bin":$PATH

  (read the new settings)
  $ source ~/.bash_profile
```

2. Clone GPPORGS project
```
$ git clone https://github.com/vkorir/gpporgs.git
 Cloning into 'gpporgs'...
 remote: Reusing existing pack: ..., done.
 remote: Counting objects: ..., done.
 remote: Compressing objects: 100% (.../...), done.
 remote: Total ... (delta ...), reused ... (delta ...)
 Receiving objects: 100% (.../...), ... MiB | ... MiB/s, done.
 Resolving deltas: 100% (.../...), done.
 Checking connectivity... done
```

3. Set up the database and install node dependencies
```
$ mysql -u root -p
(you will be prompted for a password, enter if you set it)
mysql> create database rateandreview_dev;
mysql> create user 'rarudev'@'localhost' identified by 'Rr8&RevGPPwebbz';
mysql> grant all privileges on rateandreview_dev.* to 'rarudev'@'localhost';
mysql> \quit
$ cd gpporgs
$ mysql -u rarudev -p rateandreview_dev < server/src/main/resources/gpporgs_db_init.sql
$ cd client
gpporgs/client $ npm install
```

4. Add your berkeley email with admin privileges to the database so that you can log in
```
$ mysql -u rarudev -p rateandreview_dev
mysql> insert into users value (default, ['your berkeley email'], true, default, default, default, 1577865600000, default);
mysql> \quit
```

5. Start the client applications
```
gpporgs/client $ ng serve
```
6. Open a new terminal session and start the server
```
gpporgs/server $ mvn spring-boot:run
```
7. Go to http://localhost:4200

# Install on Server

1. Generate the client production files then build a deployable war file
```
$ cd client
gpporgs/client $ ng build --prod --base-href ./
gpporgs/client $ cd ../server
gpporgs/server $ mvn clean package 
```

2. If you made any changes to the tables structure, generate a new mysql dump
```
$ mysqldump -u [mysql username] -p --databases rateandreview_dev > rateandreview_dev.sql
```

3. Copy the files to Blum server. If you don't have credentials email Lars (larsrohr@eecs.berkeley.edu)
```
gpporgs/server $ scp rateandreview_dev.sql target/gpporgs.war [blum username]@blumweb1.berkeley.edu:/home/[blum username]
```

4. ssh into the Blum server and replace the old files
```
gpporgs/server $ ssh [username]@blumweb1.berkeley.edu
[[blum username]@blumweb1 ~]$
```

5. Find the pid of the currently running website and kill it before replacing the old files
```
[[blum username]@blumweb1 ~]$ sudo netstat -lntp | grep -w ':8080'
tcp   0   0 :::8080      :::*       LISTEN      [pid]/java
[[blum username]@blumweb1 ~]$ kill [pid]
```

6. Replace mysql tables and data
```
[[blum username]@blumweb1 ~]$ mysql -u [mysql username] -p rateandreview_dev < rateandreview_dev.sql
```

7. Replace the war file and restart the web server from the dev root directory
```
[[blum username]@blumweb1 ~]$ sudo cp gpporgs.war /project/eecs/blumcenter/www/gpporgs/dev/gpporgs.war
[[blum username]@blumweb1 ~]$ java -jar gpporgs.war |& tee -a /tmp/gpporgs.log &
```

