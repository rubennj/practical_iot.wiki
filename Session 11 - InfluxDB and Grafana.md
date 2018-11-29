# Monitoring our sensors data with InfluxDB and Grafana #

## Goal ##

Following this guide, you will be able to store the board data in a InfluxDB database, make Grafana fetch data from the InfluxDB database and draw highly customizable diagrams with Grafana.

The architecture is shown in the next figure:

![Captura de pantalla 2018-11-29 a las 22.16.39.png](https://bitbucket.org/repo/kMKX5xR/images/3818040113-Captura%20de%20pantalla%202018-11-29%20a%20las%2022.16.39.png)

## What is InfluxDB? ##

InfluxDB is **a time series database** used as a data store for any use case involving large amounts of time-stamped data, including DevOps monitoring, log data, application metrics, **IoT sensor data**, and real-time analytics. InfluxDB also offers a SQL-like query language for interacting with data.

Finally, we should see a database like this:

![influxdb.png](https://bitbucket.org/repo/kMKX5xR/images/2722168660-influxdb.png)

InfluxDB provides a SQL-like language, 

## What is Grafana? ##

...

Finally, we should see a graph like this:

![grafana-example-board.png](https://bitbucket.org/repo/kMKX5xR/images/673760391-grafana-example-board.png)

## First stage: sending data to a database InfluxDB ##

...

How to use [InfluxDB in Grafana](http://docs.grafana.org/features/datasources/influxdb/).

https://community.openhab.org/t/influxdb-grafana-persistence-and-graphing/13761


## Second stage: monitoring data from Grafana ##

Now, the lecturer is going to show how to create a simple Dashboard using Grafana. Please, pay attention because then it will be your turn.

## Third stage: building our own database (working in pairs) ##

Since the Raspberry Pi boots from an SD card, it is not recommendable to be writing lots of data to an SD card, so we will install InfluxDB and Grafana on a common PC, in this case, using the PCs of the laboratory, running Ubuntu 18.04.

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

Acceder a la shell:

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
To configure Grafana, open a new browser window to the server on port 3000, logged in with the default admin password (admin) and ran through the setup wizard. Add a data source such as it is shown in the next screenshot: select InfluxDB, left the defaults for everything except the Database Name, User and Password, for which use the "grafana-user" read only account created earlier.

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
After that, remember to restart the service.

# References #

InfluxDB Official Documentation: https://docs.influxdata.com/influxdb/v1.7/introduction/getting-started/

Tutorial: www.definit.co.uk/2018/07/monitoring-temperature-and-humidity-with-a-raspberry-pi-3-dht22-sensor-influxdb-and-grafana/