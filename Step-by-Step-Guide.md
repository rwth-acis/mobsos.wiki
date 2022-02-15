# Step-by-Step Tutorial

In this tutorial, you will learn basic concepts of MOBSOS and how to set up required services locally. We will start a test las2peer network and use some features of MOBSOS. It is highly recommended to be familiar with las2peer and start las2peer networks.
(useful docs:
[Step by Step First Service](https://github.com/rwth-acis/las2peer-template-project/wiki/Step-By-Step%3A-First-Service),
[Starting A las2peer Network](https://github.com/rwth-acis/las2peer-template-project/wiki/Starting-A-las2peer-Network))

MobSOS is comprised of the following services:

* MobSOS Data processing: This service is used to save the logged messages in the database
* las2peer Contact Serrvice: This service manages the communities inside your network.  
* MobSOS Success Modeling: This service is used to create MobSOS success models for communinities and services in the las2peer network
* MobSOS Query visualization service: This service is used to retrieve data for the visualizations of success measures
* MobSOS Surveys: This service is used to create surveys.

## Prerequisites

There are several prerequisites for development using las2peer.

* Java 17 (in some cases 8, or 14. Please check the respective documentation for the service for compatibility)
* Gradle (or ANT for some services). Make sure to install the Gradle distribution that is compatible with the Java version required for your project. Check the [Compatability Matrix](https://docs.gradle.org/current/userguide/compatibility.html) for more information.
* MySQL for some services
Please make sure that both Java and Gradle are installed on your system. Follow the MySQL setup section below

## Set up MySQL

MobSOS logs messages in a MySQL database. First, you need to set up the database for storing the monitoring data.

### Using Docker

If you have Docker installed on your machine, you can run MySQL from inside a docker container. Please note that there might be incompatibility issues when running a Windows operating system, in this case, we recommend running MySQL locally. Refer to the next session for running MySQL locally.
[Official image](https://hub.docker.com/r/mysql/mysql-server/),
[Documentation](https://dev.mysql.com/doc/refman/5.7/en/installing.html)

First, pull the image:

 docker pull mysql/mysql-server:5.7

Then run you database:

 docker run --name=mysql -d -e MYSQL_ROOT_HOST=% -e MYSQL_ROOT_PASSWORD=123 mysql/mysql-server:5.7

Wait until the container is healthy:

 docker ps

Check you can access the instance:

 mysql -u root -p --protocol=tcp

### Using a local MySQL server

Download the [MySQL Community Server](https://dev.mysql.com/downloads/mysql/) and follow the installation wizard. Note that you will have to provide a password for the root user. We will need that password later.
On Windows, after the installation, you might need to start the MySQL server (You can also add it to the startup tasks refer to [this](https://superuser.com/a/666523)). Add the binary folder location of MySQL to your`PATH` environment (`C:\Program Files\MySQL\MySQL Shell 8.0\bin\` in our case). Run `mysql --version` to check if the installation was successful.
Run

```bat
mysql -u root -p <your-password>
```

to check the connection to the database

## Set up MobSOS Data Processing

* Clone the repo [mobsos-data-processing](https://github.com/rwth-acis/mobsos-data-processing).

* Create the database:

  ```bat
  mysql -u root --protocol=tcp -e 'CREATE DATABASE LAS2PEERMON;'
  ```

* Make sure you are in the root directory of mobsos-data-processing. Set up the required tables:

  ```bat
  mysql -u root --protocol=tcp LAS2PEERMON < etc/create_database.sql
  ```

* Update `etc/i5.las2peer.services.mobsos.dataProcessing.MobSOSDataProcessingService.properties` file  
  (at least the `databasePassword` field)
* Make sure you are using the right Java version (provided in the `gradle.properties` file):

  ```bat
  java --version
  ```

* Build the project:
  The project is built using gradle

  ```bat
  ./gradlew build
  ```

* Run the service. On Linux or MacOS:

  ```sh
  ./bin/start_network.sh
  ```

  For Windows:

  ```bat
  ./bin/start_network.bat
  ```

this will run the service listening on port 9011 by default.
You can test that the node is running by opening a browser and typing `localhost:8080` into the address bar. You should see a Page called las2peer Node Front-End.
Make sure not to close the terminal as this will also shut down the node and the services running on it.
Type

```bat
getLocalNodeInfo()
```

into the interactive shell. This will provide you with the following info

```xml
i5.las2peer.tools.L2pNodeLauncher@52d6cd34 > getLocalNodeInfo()
  ok  
        result: 
<las2peerNode>
        <adminEmail>las2peer@dbis.rwth-aachen.de</adminEmail>
        <description>This node hosts the MobSOS Data Processing Service</description>
        <services>
                <serviceClass>i5.las2peer.services.mobsos.dataProcessing.MobSOSDataProcessingService@1.0.1</serviceClass>
        </services>
        <nodeHandle>
                <plain><![CDATA[[RSNH: <0xB47FD5..>/USER/192.168.178.58:9011]]]></plain>
                <serialized encoding="base64">...</serialized>
        </nodeHandle>
</las2peerNode>

status: OK_PROCEED
```

Note down the IP address (in our case `192.168.178.58:9011`) used as we will need it later. We will refer to it as `IP_OF_MOBSOS` from now on

## Custom Las2Peer Service

If you want to monitor an existing service, you can skip this step. In this step we set up the service whose metrics we want to observe. It is recommended to read [this manual](https://github.com/rwth-acis/mobsos-data-processing/wiki/Manual) here.
We implement a toy service that has only one method which returns 'hello world' and sends a random number from 0 to 100 as a metric to the MOBSOS. Here is its code:

```java
public class NewService extends Service {  
    public String helloWorld() {  
        int randomNumber = (int) Math.floor(Math.random() * 100);  
        Context.get().monitorEvent(
                MonitoringEvent.SERVICE_CUSTOM_MESSAGE_1,
                String.valueOf(randomNumber));  
        return "Hello World!";
    }
}  
```

Next, build your service. Then, edit the start script and add these options: `--observer -b IP_OF_MOBSOS:9011 -p 9012` to run it on port 9012 and connect it to the Data-Processing service.
The `--observer` flag is used to monitor the service.
This will also start webConnector on port 8080. On editing other services' start script you should remove the `startWebConnector` command otherwise you will get "port is already in use" error.

Now we want to test our method. In the interactive command line of your service type:

```bat
registerUserAgent('alice', 'pwalice')
```

To be registered as alice. Then run you method with:

```bat
invoke('i5.las2peer.services.newService.NewService@1.0.0','helloWorld', '')
```

Here you should see

```bat
result: Hello World!
```

And you can verify that your custom message has submitted to the database by running

```sql
select * from message order by id desc limit 10;
```

 on your database.

## Contact Service

The contact service is used to create communities. You need to be part of a community or create a new one to create a MobSOS Success model
clone the project and build it.

```bat
./gradlew build
```

Then, edit the start script and add these options: `-b IP_OF_MOBSOS:9011 -p 9013` to run it on port 9013 and connect it to the network.

We will add a community later when we have set up the Evaluation Center.

## Query Visualization Service

Now we want to visualize our metric. Edit the property file in the `etc` directory. Then build the project

```bat
./gradlew build
```

Then, edit the start script and add these options: `-b IP_OF_MOBSOS:9011 -p 9014` to run it on port 9014 and connect it to the network

To check every service is connected you can use las2peer node frontend: <http://localhost:8080/las2peer/webapp/status>
You should see nodes with 9012, 9013, 9014 ports on the _Known Nodes In Network_ part. If any service is not visible there you can restart that node.

Then we will run the frontend server. To do so, follow the steps in the [README](https://github.com/rwth-acis/mobsos-query-visualization/blob/development/README.md#frontend). This is only for testing queries. For success modeling, we will use the [MobSOS Evaluation Center](https://github.com/rwth-acis/mobsos-evaluation-center)

Then in your browser open [http://localhost:5500/](http://localhost:5500/) and login using your oidc credentials.

Click on manage databases, add your database properties.  Use the following data:

* _Database Key_: `localhost`
* _database_: `las2peermon`
* _host_: `localhost`

Then you can run the following SQL query to see the metric values:

```sql
SELECT remarks FROM message 
WHERE event = 'SERVICE_CUSTOM_MESSAGE_1'
ORDER BY id DESC
LIMIT 10
```

You can have a more beautiful visualizations like histogram by changing the query to:

```sql
SELECT floor(remarks/10)*10 AS bin, count(*) AS count FROM message 
WHERE event = 'SERVICE_CUSTOM_MESSAGE_1'
GROUP BY bin
ORDER BY bin DESC
```

And changing the visualization type to _Google Bar Chart_.

For more information refer to this [Manual](https://github.com/rwth-acis/mobsos-query-visualization/wiki/Tutorial)

## Success Modeling Service

initialize the tables in the database

```bat
  mysql -u root -p --protocol=tcp < ./bin/db.sql
```

Edit the properties file in the etc folder.
Edit properties file to set database variables and build the project:

```bat
./gradlew build
```

Then, edit the start script and add these options: `-b IP_OF_MOBSOS:9011 -p 9015` to run it on port 9015 and connect it to the network.

## Evaluation Center

Run `npm install` the first time you cloned the project.

In the file `environments.ts`:

* Change `useLas2peerServiceDiscovery` to `false`
* Change `las2peerWebConnectorUrl` to `http://127.0.0.1:8080`

Run `npm run start` to run the server. Navigate to `http://localhost:4200/`

Log yourself in using the top right corner button.
Click on your avatar _--->_ _Manage Groups_. There you can create a community.

Now on the top left corner you can select your newly created community. (Refreshing the page may be necessary)

Now select `switch application` and select your custom las2peer service (eg. `i5.las2peer.services.newService.NewService`)

Toggle the edit mode.
Click on _+_ near _System Quality_.  Choose a name for your factor. Click _add measure_. Enter the following data:

* name: myMeasure
* query name: myQuery
* SQL:
 `SELECT floor(remarks/10)*10 AS bin, count(*) AS count FROM message WHERE event = 'SERVICE_CUSTOM_MESSAGE_1' GROUP BY bin ORDER BY bin DESC`
* Visualization: chart
* Type: Bar Chart

After saving this you can see your measurement on the main page. Hurrah! 🎉🥳

## Surveys

initialize the database

 mysql -u root -p --protocol=tcp < etc/sql/schema.sql

Edit the properties file in the etc folder.

* staticContentUrl --> Comment this line
* oidcClientId=localtestclient

switch to java 8.  build the project.

 ant all

Edit the start script as before to run it on port 9016.
