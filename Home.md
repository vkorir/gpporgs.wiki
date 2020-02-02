# Table of Contents

* [Introduction](#introduction)
* [What You Need](#what-you-need)
* [Initial Set Up](#initial-set-up)
* [Install GPPORGS on a server](#install-on-server)

# Introduction
This is a quick and easy way to start developing GPPORGS using java, maven, and git on Mac. It uses maven's embedded-tomcat server and mysql database.

# What You Need
* A Mac or Windows PC running Windows 10 with admin permission
* [[JDK 8|http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html]]
* [[Maven 3.6+|http://maven.apache.org/download.cgi]]
* [[Git 2.20+|http://git-scm.com/downloads]]
* [[Node v11.9+|https://nodejs.org]]

For mac users, it may be easiest to use [[brew|https://brew.sh]] to install the dependencies. 
```
$ brew install maven
$ brew install node
$ brew install git
...
```

# Initial Set Up
1. Download and install jdk, maven, git, and node. Set JAVA_HOME variable to point to your jdk, and add maven to your PATH.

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
3 Install node dependencies
```
 $ npm install
```
4. Make gpporgs.sh script file executable
```
 $ cd gpporgs
 WISE $ chmod u+x gpporgs.sh
```

# Install On Server