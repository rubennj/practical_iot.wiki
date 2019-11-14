# Introduction #

The objective of this practical session is to become familiar with the REST services, with the POSTMAN app and with the python library "urllib" to publish and consume data through the http protocol. In this way, our Raspberry will be able to upload the data obtained from its entries to a REST server. This data can be easily accessed through any browser / application.

![REST_Estructura.png](https://bitbucket.org/repo/AbBjrB/images/3925934991-REST_Estructura.png)


# Exercise 1: Create an account #

We will be working with an online REST service provider called Altair SmartCore. The first thing you have to do is to create an account:

Altair Web: [Altair Smartnetworks](https://www.altairsmartworks.com/)

And create a device as well.

![devices.png](https://bitbucket.org/repo/kMKX5xR/images/1960977581-devices.png)

Once you have your account, we can start feeding it with data.

# Exercise 2: Postman #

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

To post data we need some more parameters. Use the same ULR and APIKEY, but in the body include the following:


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

You need to find the id_developer code and execute a DELETE method.

![example_delete.png](https://bitbucket.org/repo/kMKX5xR/images/3646750700-example_delete.png)

--


- Delete (DELETE method): to delete an item we have to use the "id" field and the "etag" field, to make sure we do not delete it by accident. For this, in the URL we will add the "id" (ip:5000/medida/id). And we will add a field in the header: IF-Match = etag. We get the etag by doing a GET, or we get directly every time we make a POST.

![REST_Postman_delete1.png](https://bitbucket.org/repo/AbBjrB/images/3452752153-REST_Postman_delete1.png)

- Modify (PATCH method): finally, if we want to modify a field, we can use the PATCH method. For this we will use the headers "If-Match" and "Content-Type" as we have done previously, and in "body" we will add the parameters that we want to modify, for example:

```
#!JSON

{“valor”: 11}
```
in the form provided by Postman.

![REST_Postman_patch1.png](https://bitbucket.org/repo/AbBjrB/images/3874536755-REST_Postman_patch1.png)


# Exercise 2: Python- urllib #

Next we will do the same but in one of our programs in Python. For this we will use the library "urllib".

## Part 2.1 - Get##

Below is a program to obtain the resources:

```
#!python

#!/usr/bin/python3
import http.client
import urllib.request
import urllib.parse
import json
import sys
import time

# Read URL from the command line, ej.: python3 ./demo-get.py http://127.0.0.1:5000/medida
api_url = sys.argv[1]

# Create a URL request
req = urllib.request.Request(api_url)

# Normally you have to specify the method you are going to use: GET, POST, DELETE, etc. 
# Not necessary for GET
#req.get_method = lambda: "GET"

# Make the request
f = urllib.request.urlopen(req)

# Print the message received
data=json.loads(f.read().decode('utf-8'))
print(json.dumps(data,indent=4,sort_keys=True))

# For accents add ensure_ascii=False
#print(json.dumps(data,indent=4,sort_keys=True,ensure_ascii=False))
```
Run the program and check that what we get is the same as we see through the browser/Postman.

## Part 2.1 - POST ##

Now what we are going to do is upload a resource. The resource must be formed by: city, identifier, type, date and value. The type can be: temp, hum or ilu. The date should be a string (for example timestamp or date time formatted to "Tue, 02 Apr 2013 10:29:13 GMT").

We will add a header and a body with the data.

```
#!python

# Content is JSON UTF-8
headers = {'Content-type': 'application/json; charset=utf-8'}

# Values to be sent
params = {"tipo": "temp",
      "identificador": "t002",
      "ciudad": "madrid",
      "fecha": "Mon, 09 May 2016 21:29:13 GMT",
      "valor": 30}

# For the time we can use:
# fecha_actual = datetime.datetime.now().strftime('%a, %d %b %Y %H:%M:%S GMT')
# and assign "fecha" = fecha_actual

# JSON encoding
binary_data = json.dumps(params).encode('ascii')

# Make the request
req = urllib.request.Request(api_url,binary_data,headers)
```

## Part 2.1 - PATCH ##

Next, we are going to modify an existing resource (for example, a temperature value). To indicate that we are going to modify an existing resource we use PATCH. Note that we can only modify one item of the resource, not the entire resource. For this we need the resource ID, and the etag (so we can not change it by accident).

```
#!python

# URL incluyes the resource ID in this case.
api_url = "http://127.0.0.1:5000/medida/5910a757a67fff063bc8d6ff"

params = {"valor": 13}
binary_data = json.dumps(params).encode('ascii')

req = urllib.request.Request(api_url,binary_data)

# Another way to add the header params.
req.add_header('If-Match','64761e90aca2c752a7a2aba550f089819842929b')
# If-Match means that the etag matches the value

req.add_header('Content-type','application/json; charset=utf-8')

# PATCH method
req.get_method = lambda: "PATCH"

f = urllib.request.urlopen(req)
```

Check in the browser that we have changed the temperature value.

## Part 2.1 - DELETE##

Now we are going to delete a resource.

```
#!python

# URL incluyes the resource ID in this case.
api_url = "http://127.0.0.1:5000/medida/59108e18a67fff063bc8d6fe"

req = urllib.request.Request(api_url)

# etag is needed
req.add_header('If-Match','eb2f468381f0901c51b3f3528a20e80168d0a0cd')

req.get_method = lambda: "DELETE"
f = urllib.request.urlopen(req)
print(f.read().decode('utf-8'))
```

Check it has been deleted.

## Home exercise ##

Write a program that receives data from the server, and delete the oldest one (always leaving at least one data on the server).


# EXERCISE 3: Altair Smartcore (formerly CARRIOTS) #

Check the [Altair SmartCore Documentation](https://www.altairsmartworks.com/smartcore/developers/documentation/api/data_management)

Altair Web: [Altair Smartnetworks](https://www.altairsmartworks.com/)

## POST in Altair Smartcore ##

As we did with the our server, we will use "urllib" to send data to our Carriots account. For this we need to create an account and create a device. We also need the KEY API and the device ID, which we will obtain in the Carriots website:
My Settings> My Account> Full Privileges Apikey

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

## OPTIONAL: ALERTS by EMAIL ##

It may be useful to receive a notification by email when an event occurs, for example when a door is opened. We can tell Altair Smartcore to send us an email when a message is received.

-Create a device

-Create a Listener, in Rules Management > Wizard Create Listener > Send Email. Select Device in Entity Type.

![Carriots_alert_1.png](https://bitbucket.org/repo/AbBjrB/images/1330064783-Carriots_alert_1.png)

-Configure your email

![Carriots_alert_2.png](https://bitbucket.org/repo/AbBjrB/images/859970132-Carriots_alert_2.png)

-Test it!