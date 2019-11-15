# Introduction #

The objective of this practical session is to become familiar with the REST services, with the POSTMAN app and with the python library "urllib" to publish and consume data through the http protocol. In this way, our Raspberry will be able to upload the data obtained from its entries to a REST server. This data can be easily accessed through any browser / application.

![REST_Estructura.png](https://bitbucket.org/repo/AbBjrB/images/3925934991-REST_Estructura.png)


# PART 1: Create an account #

We will be working with an online REST service provider called Altair SmartCore. The first thing you have to do is to create an account:

Altair Web: [Altair Smartnetworks](https://www.altairsmartworks.com/)

And create a device as well.

![devices.png](https://bitbucket.org/repo/kMKX5xR/images/1960977581-devices.png)

Once you have your account, we can start feeding it with data.

# PART 2: Postman #

To get familiar with the REST protocols we will start working with a tool called POSTMAN. It is a "Chrome" extension. It can be installed directly from the "Chrome" extensions (or in the Raspberry Pi, "Chromium"). In newer versions it is a standalone application. POSTMAN will allow us to get familiar with the commands GET, POST, DELETE, etc.

In order to use Altair SmartCore, for security reasons, every operation needs your own APIKEY. LEt's start.

## GET ##

The GET method allows us to receiver data from the server. You need the URL,

Try these ones:
http://api.carriots.com/streams for streams
http://api.carriots.com/devices for devices

Enter the URL on the method field and the APIKEY in the "Headers" section:

carriots.api = YOUR_APIKEY

![example_getmethod.png](https://bitbucket.org/repo/kMKX5xR/images/2387393740-example_getmethod.png)

You should get some data or probably not because you have just created your account. So let's upload some data.

## POST ##

To post data we need some more parameters. Use the same URL and APIKEY, but in the body include the following:


```
#!JSON

{
        "protocol":"v2",
        "at":1573731687,
        "device":"Pi1@fishminator.fishminator",
        "data":{
                "temp":"21",
                "hum":"58"
        }
}
```
The "at" field is the date, in UNIX timestamp format. Check it out here:
https://www.unixtimestamp.com/

The "device" field is the name of your device, the one you have created just before.

The "data" field is the data you want to upload.

You should get an OK message: {"response":"OK"}

![example_post.png](https://bitbucket.org/repo/kMKX5xR/images/351052524-example_post.png)

Now that you have data, you can request the data in order, using in the param tab the param "order" with the value 1 or -1 (check the documentation: https://www.altairsmartworks.com/developers/documentation/api/data_management)

You can request the data of specific stream, adding the ID_developer to the URL:

http://api.altairsmartcore.com/streams/-- ID_developer --/

Or as a "param" in the tab:

![example_iddeveloper.png](https://bitbucket.org/repo/kMKX5xR/images/1127661561-example_iddeveloper.png)


## DELETE ##

To delete a stream, you can check the documentation:
https://www.altairsmartworks.com/developers/documentation/api/data_management

You need to find the id_developer code and execute a DELETE method. Be aware of the "/" at the end!

![example_delete.png](https://bitbucket.org/repo/kMKX5xR/images/3646750700-example_delete.png)



# PART 3: Altair Smartcore (formerly CARRIOTS) #

Check the [Altair SmartCore Documentation](https://www.altairsmartworks.com/smartcore/developers/documentation/api/data_management)

Altair Web: [Altair Smartnetworks](https://www.altairsmartworks.com/)

## POST in Altair Smartcore ##

We will use the library "urllib" to send data to our SmartCore account. For this we need to have an account and a device. We also need the APIKEY and the device ID, which we will obtain in the website:
Settings> APIKEYS> Full Privileges Apikey

For this we will use the following instructions:

```
#!python

#!/usr/bin/python3
import http.client
import urllib.request
import urllib.parse
import json
import time

# Carritos URL to send data streams
api_url = "http://api.altairsmartcore.com/streams"

# ID of our device (something like algo@user.user)
device = "*******"

# YOUR APIKEY (long number)
api_key = "8574875bv7b480bv748075”

# Content type: JSON
content_type = "application/json"     

# Date: timestamp
timestamp = int(time.time())

# Data (you can change it if you want)
mydata = {'tipo': 'temp',
      'identificador': 't003',
      'ciudad': 'Segovia',
      'fecha': 'hoy',
      'valor': 30}

# Required (and optional) parameters
params = {"protocol": "v2",
              "device": device,
              "at": timestamp,
              "data": mydata}
binary_data = json.dumps(params).encode('ascii')

# HEADER (do not forget the APIKEY)
header = {"User-Agent": "raspberrycarriots", "Content-Type": content_type,"carriots.apikey": api_key}

req = urllib.request.Request(api_url,binary_data,header)
f = urllib.request.urlopen(req)
print(f.read().decode('utf-8'))
```

Send a couple of messages to have data in the account.

## GET in Altair Smartcore ##

We can make requests to Carriots to receive data about projects, services or devices. Of course, we will always need to indicate our API KEY.
Example of device request (http://api.carriots.com/devices/):


```
#!python

api_url = "http://api.altairsmartcore.com/devices"
api_key = "8yt9y58gy94y8g5"  # Replace it

header = {"carriots.apikey": api_key}

req = urllib.request.Request(api_url,None,header)
#req.get_method = lambda: "GET"
f = urllib.request.urlopen(req)

data=json.loads(f.read().decode('utf-8'))
print(json.dumps(data,indent=4,sort_keys=True))
```

If we want to show the data instead of the devices, we should use:

```
#!python

api_url = http://api.altairsmartcore.com/streams

```

We can use parameters to limit the number of received elements ("max") or the order ("order"), -1 means reverse order:

```
#!python

api_url = "http://api.altairsmartcore.com/streams?max=2&order=0" # To get the 2 most recent streams
```

Do tests by accessing the Altair Smartcore information of your account.

## DELETE in Altair Smartcore: HOME WORK ##

Use the Delete method to delete data in Altair Smartcore.

# Exercises #

## Exercise 1 ##

Write a program that reads data from a sensor and post it in your SmartCore account.

## Exercise 2 ##

Write a program that receives data from the server, and delete the oldest one (always leaving at least one data on the server).


## OPTIONAL: ALERTS by EMAIL ##

It may be useful to receive a notification by email when an event occurs, for example when a door is opened. We can tell Altair Smartcore to send us an email when a message is received.

-Create a device

-Create a Listener, in Rules Management > Wizard Create Listener > Send Email. Select Device in Entity Type.

![Carriots_alert_1.png](https://bitbucket.org/repo/AbBjrB/images/1330064783-Carriots_alert_1.png)

-Configure your email

![Carriots_alert_2.png](https://bitbucket.org/repo/AbBjrB/images/859970132-Carriots_alert_2.png)

-Test it!

# OPTIONAL: ALERTS on thresholds #

In this exercise we will upload temperature data to our Altair SmartCore account and create an alert to receive an email only when the temperature value exceeds a threshold.

* In the corresponding device, add a new property" called "alarmFired" with the value "false".

![Carriots_umbral_1.png](https://bitbucket.org/repo/AbBjrB/images/3605470466-Carriots_umbral_1.png)

* Let's suppose we're going to send data like: {"temp":21}

* Create a new listener, adding the following fields:
 
- If expression:

```
#!python

context.data.temp.toBigDecimal() > 25
```

 
- Then expression:

```
#!python

import com.carriots.sdk.Device;
import com.carriots.sdk.utils.Email;


def device = Device.find('YOUR DEVICE');
def alarm = device.device_properties.alarmFired;

if (alarm=="false") {
  def email = new Email();
  email.to="YOUR EMAIL";
  email.message="Alarm. Temp: " +context.data.temp;
 
  alarm="true";
  device.device_properties.alarmFired=alarm;
  device.update();
  email.send();
}
```

 
- Else expression:

```
#!python

import com.carriots.sdk.Device;
import com.carriots.sdk.utils.Email;


def device = Device.find('YOUR DEVICE');
def alarm = device.device_properties.alarmFired;

if (alarm=="true") {
  def email = new Email();
  email.to="YOUR EMAIL";
  email.message="End of alarm. Temp: " +context.data.temp;
 
  alarm="false";
  device.device_properties.alarmFired=alarm;
  device.update();
  email.send();
}
```


* Test it!!