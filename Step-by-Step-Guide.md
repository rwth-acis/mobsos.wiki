In this tutorial you will learn basic concepts of MOBSOS and how to set up required services locally. We will start a test las2peer network and use some features of the MOBSOS. It is highly recommended to be familiar with las2peer and starting las2peer networks 
(useful docs: 
[Step by Step First Service](https://github.com/rwth-acis/las2peer-template-project/wiki/Step-By-Step%3A-First-Service), 
[Starting A las2peer Network](https://github.com/rwth-acis/las2peer-template-project/wiki/Starting-A-las2peer-Network))

### Set up MySQL
First you need to set up the database for storing the monitoring data.
[MySQL :: Getting Started](https://dev.mysql.com/doc/mysql-getting-started/en/)

### Set up MobSOS Data Processing
* Clone the repo [mobsos-data-processing](https://github.com/rwth-acis/mobsos-data-processing). 

* Create the database:
  ```
  mysql -u root -e 'CREATE DATABASE LAS2PEERMON;'
  ```
* Set up the required tables:

  ```
  mysql -u root LAS2PEERMON < etc/create_database.sql
  ```
* Update `etc/i5.las2peer.services.mobsos.dataProcessing.MobSOSDataProcessingService.properties` file  
  (at least the `databasePassword` field)
* make sure you are using Java 14:
  ```
  (Mac OS) export JAVA_HOME=`/usr/libexec/java_home -v 14`
  java -version
  ```

* Build the project:

  ```
  ant all
  ```

* Run the service
  ```
  ./bin/start_network.sh
  ```