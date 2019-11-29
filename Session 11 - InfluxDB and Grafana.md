# Monitoring our sensors data with InfluxDB and Grafana #

## Goal ##

Following this guide, you will be able to store the board data in a InfluxDB database, make Grafana fetch data from the InfluxDB database and draw highly customizable diagrams with Grafana.

The architecture is shown in the next figure:

![Captura de pantalla 2018-11-29 a las 22.16.39.png](https://bitbucket.org/repo/kMKX5xR/images/3818040113-Captura%20de%20pantalla%202018-11-29%20a%20las%2022.16.39.png)

Imagine that one of the Raspberry Pis is yours and you have to send the sensors information to the database. Let's start!
 
## What is InfluxDB? ##

InfluxDB is **a time series database** used as a data store for any use case involving large amounts of time-stamped data, including DevOps monitoring, log data, application metrics, **IoT sensor data**, and real-time analytics. InfluxDB also offers a SQL-like query language for interacting with data.

InfluxDB provides a SQL-like language, with a data structure composed of **measurements** and **points**. The [Line Protocol](https://docs.influxdata.com/influxdb/v1.7/write_protocols/line_protocol_reference/) is a text based format for writing points to InfluxDB.

### Syntax of the Line Protocol ###

A single line of Line Protocol represents one data point in InfluxDB. It informs InfluxDB of the point’s measurement, tag set, field set, and timestamp.

```
#!python
<measurement>[,<tag_key>=<tag_value>[,<tag_key>=<tag_value>]] <field_key>=<field_value>[,<field_key>=<field_value>] [<timestamp>]
```

Each line, separated by the newline character \n, represents a **single point** in InfluxDB.

The following code block shows a sample of Line Protocol and breaks it into its individual components:

```
#!python

weather,location=us-midwest temperature=82 1465839830100400200
  |    -------------------- --------------  |
  |             |             |             |
  |             |             |             |
+-----------+--------+-+---------+-+---------+
|measurement|,tag_set| |field_set| |timestamp|
+-----------+--------+-+---------+-+---------+
```

Finally, in our case, we should see a database like this:

![influxdb.png](https://bitbucket.org/repo/kMKX5xR/images/2722168660-influxdb.png)

More information about **key concepts of the database** in https://docs.influxdata.com/influxdb/v1.7/concepts/key_concepts/ and about **schema design and data layout** in  https://docs.influxdata.com/influxdb/v1.7/concepts/schema_and_data_layout/.

## What is Grafana? ##

Grafana is an open source visualization tool, which runs as a web application, that can be used on top of a variety of different data stores (backends) but is most commonly used together with Graphite, InfluxDB, and also Elasticsearch and Logz.io. It is a general purpose dashboard and graph composer.

Finally, we should see a graph like this:

![grafana-example-board.png](https://bitbucket.org/repo/kMKX5xR/images/673760391-grafana-example-board.png)

## First stage: sending data to a database InfluxDB ##

Let’s get some data going into the InfluxDB (in this case, temperature and reed sensors). For doing this, in your Pi, you must create a new python script and modify the values indicated. Don't forget to copy the files: temperature.py and reed.py.

```
#!python

import time
import sys
import datetime
from temperature import * 
from reed import *
from influxdb import InfluxDBClient
# Configure InfluxDB connection variables
host = "WRITE_HERE_THE_IP_OF_THE_LECTURER_PC" # Lecturer's IP
port = 8086 # default port
user = "WRITE_HERE_USER_DATABASE" # the user/password created for the pi, with write access
password = "WRITE_HERE_PASSWORD_FOR_THE_USER_DATABASE" 
dbname = "WRITE_HERE_THE_DATABASE" # the database we created earlier
interval = 60 # Sample period in seconds
# Create the InfluxDB client object
client = InfluxDBClient(host, port, user, password, dbname)
# think of measurement as a SQL table, it's not...but...
measurement = "temperature"
measurement2 = "reed"
# location will be used as a grouping tag later
location = "WRITE_HERE_THE_NAME_OF_YOUR_ROOM"
# Run until you get a ctrl^c
try:
    while True:
        # Read the temp sensor using the configured driver
        temperature = # WRITE_HERE_THE_CALL_TO_GET_TEMPERATURE
        iso = time.ctime()
        reed = # WRITE_HERE_THE_CALL_TO_GET_TEMPERATURE
        # Print for debugging, uncomment the below line
        print("[%s] Temp: %s, Reed: %s" % (iso, temperature, reed)) 
        # Create the JSON data structure
        data = [
        {
          "measurement": measurement,
              "tags": {
                  "location": location,
              },
              "time": iso,
              "fields": {
                  "value" : temperature
              }
          }
        ]
	# Create the JSON data structure
        data2 = [
        {
          "measurement": measurement2,
              "tags": {
                  "location": location,
              },
              "time": iso,
              "fields": {
                  "value" : reed
              }
          }
        ]
        # Send the temperature measurement to InfluxDB
        client.write_points(data)
        # Send the reed measurement to InfluxDB
        client.write_points(data2)
        # Wait until it's time to query again...
        time.sleep(interval)
 
except KeyboardInterrupt:
    pass
```

After that, run the script:


```
#!python

$python myscript.py
```

Make sure you have the influexdb client installed:

```
#!python

$pip install influxdb
```

If it is right, the database in the lecturer's PC will receive every 60 seconds the information of your temperature and your reed sensors.

Pay attention about how to interact with the InfluxDB from the shell, because then it will be your turn.

## Second stage: monitoring data from Grafana ##

Now, the lecturer is going to show how to create a simple Dashboard using Grafana. Please, pay attention because then it will be your turn.

## Third stage: building our own database (working in pairs) ##

Since the Raspberry Pi boots from an SD card, it is not recommendable to be writing lots of data to an SD card, so we will install InfluxDB and Grafana on a common PC, in this case, **using the PCs of the laboratory, running Ubuntu 18.04**.

### Install InfluxDB and create a database ###

The first step is to add the InfluxDB source to the apt repository by creating a new repository file, installing the public key, updating apt-get and then installing influxdb:


```
#!python

    echo "deb https://repos.influxdata.com/ubuntu bionic stable" | sudo tee /etc/apt/sources.list.d/influxdb.list
    sudo curl -sL https://repos.influxdata.com/influxdb.key | sudo apt-key add -
    sudo apt-get update
    sudo apt-get install influxdb -y
    sudo service influxdb start
```

How to access to the shell:

```
#!python

$ influx -precision rfc3339
Connected to http://localhost:8086 version 1.7.1
InfluxDB shell version: 1.7.1
Enter an InfluxQL query
>

```
*The InfluxDB HTTP API runs on port 8086 by default.*
*The -precision argument specifies the format/precision of any returned timestamps. In the example above, rfc3339 tells InfluxDB to return timestamps in RFC3339 format (YYYY-MM-DDTHH:MM:SS.nnnnnnnnnZ).*

**Set up authentication**

* Create at least one admin user.
```
#!python
create user admin with password 'raspberry' with all privileges
```
* Create two non-admin users:

```
#!python
create user "board-user" with password '12345678'
create user "grafana-user" with password '12345678'
grant all on "sensorsdb" to "board-user"
grant read on "sensorsdb" to "grafana-user"
```

More details: https://docs.influxdata.com/influxdb/v1.7/administration/authentication_and_authorization/

* By default, authentication is disabled in the configuration file and by default it’s wide open (**very dangerous**). So, edit /etc/influxdb/influxdb.conf and add auth-enabled = true to the [http] section. This will enable basic authentication (this doesn’t take effect until you’ve actually configured an admin user). 

* Restart the service for the changes to take effect.

```
#!python
sudo service influxdb restart

```

**Exploring the schema**

Here there are useful query syntax for exploring your schema:

```
#!python

auth // --> to login with the database user

show databases   // --> to list the databases

create database name  // --> to create a database

use database name  // --> to connect to a database

show users  // --> to list the users

show measurements // --> to list the measurements

select * from measurement  // --> to list the points of a measurement
```

### Install Grafana and create the dashboards ###

Similarly to the InfluxDB install, you must add the repository, trust the public key and update and install using apt:

```
#!python

    echo "deb https://packagecloud.io/grafana/stable/debian/ stretch main" | sudo tee /etc/apt/sources.list.d/grafana.list
    curl https://packagecloud.io/gpg.key | sudo apt-key add -
    sudo apt-get update
    sudo apt-get install grafana
    sudo service grafana-server start
```
To configure Grafana, open a new browser window to the server on port 3000 (http://localhost:3000), logged in with the default admin password (admin) and ran through the setup wizard. Add a **data source** such as it is shown in the next screenshot: select InfluxDB, left the defaults for everything except the Database Name, User and Password, for which use the "grafana-user" read only account created earlier.

![create-data-source-grafana.png](https://bitbucket.org/repo/kMKX5xR/images/2981233608-create-data-source-grafana.png)

If you want to disable user signup and enable anonymous, access in the configuration file /etc/grafana/grafana.ini and modify next lines:

```
#!python

[users]
# disable user signup / registration
allow_sign_up = false
...
[auth.anonymous]
# enable anonymous access
enabled = true
```
After that, remember to restart the service. Now you can create your first dashboard using your own InfluxDB.

# References #

InfluxDB Official Documentation: https://docs.influxdata.com/influxdb/v1.7/introduction/getting-started/

Grafana Official Documentation: http://docs.grafana.org/

Using InfluxDB in Grafana (Official Documentation): http://docs.grafana.org/features/datasources/influxdb/