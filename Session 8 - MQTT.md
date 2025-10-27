# Presentación #

The objective of this session is to use the MQTT protocol for sending and receiving data between different systems.
In this way, our system (Raspberry Pi), acting as "publisher", will be able to share the data obtained through its I/O with different clients simultaneously. In the same way, acting as "subscriber", it can receive data from various Internet entities.

![MQTT chart](https://bitbucket.org/repo/kMKX5xR/images/1527580823-Captura%20de%20pantalla%202025-02-28%20a%20las%2017.51.59.png)


In this tutorial students can find some exercises that they must develop during the session. In any case, they must be finished for the next session. The material, both hardware and software, available for the student is described below.

# Material #
## Hardware ##

The initial model for this subject is formed by the following components:

* Raspberry Pi 3 / 4 / 5 /400

* Sensors and actuators board: buttons, temperature sensor, reed sensor, LEDs, senseHAT.

## Software ##
We will use RASPBIAN last version available.


# Installations #

You have to install, in first place, Mosquito. In the command line, type:

```shell

sudo apt install mosquitto
sudo apt install mosquitto mosquitto-clients
```

And, in second place, the Paho-MQTT library. It has to be installed in a virtual environment (use any name for the environment in stead of env_name):

```shell
python3 -m venv env_name
source env_name/bin/activate
pip3 install paho-mqtt
```

Use deactivate when finished.

# Exercise 1: Mosquito broker/client #

In this exercise we are going to get familiar with the use of the commands that Mosquitto provides for the command line.

*Eclipse Mosquitto™ is an open source message broker that implements the MQTT protocol versions 5.0, 3.1 and 3.1.1. MQTT provides a lightweight method of carrying out messaging using a publish/subscribe model.* 

As we have seen, to implement a publish-subscribe communication we need a broker. For this we can build one ourselves, or use a free one over the Internet. At first we will use free brokers provided by Mosquitto itself, Eclipse IoT or hivemq:

* test.mosquitto.org

* broker.hivemq.com

### Part 1.

The first thing we will do is to subscribe to a topic. As we do not know the topics available, use a wildcard:

```shell

mosquitto_sub -h test.mosquitto.org -t "#" -v

```

We will get a lot of messages. Cancel it (CTRL + C).
Let's analyze the parameters:

* -h: selects the host, the broker to which we connect

* -p: selects the port, when it is not selected the default port is used, 1883, not encrypted (everyone can see it).

* -t: selects the topic

* -v: verbose, to see the whole message (if it is not set, only the payload is visible)

* -m: the message to send. It can be a number, a string of characters, or even a file.

### Part 2.

Subscribe only to some of the topics we have received previously.

### Part 3.

Open another terminal. Use one terminal to publish, and another to subscribe. Create a topic of your choice, for example "/etsidi/iot/temp"
In a terminal execute:

```shell

mosquitto_sub -h test.mosquitto.org -t /etsidi/iot/# -v
```

In the other terminal:

```shell

mosquitto_pub -h test.mosquitto.org -t /etsidi/iot/temp -m 21.3

```
Try sending a string: Hola, and "Hola". Do quotes make any difference?

### Part 4. 

Now let's set up our own broker on our Raspberry Pi. This is immediate, because when installing mosquitto on the Raspberry Pi, we automatically install a broker that runs automatically on port 1883 when starting the Raspberry. So we can do the same as before, but without the host:
In a terminal:

```shell

mosquitto_sub -t /etsidi/iot/temp -v
```

In the other terminal:

```shell

mosquitto_pub -t /etsidi/iot/temp -m 21.3
```

This is equivalent to:

```shell
mosquitto_sub -h 127.0.0.1 -t /etsidi/iot/temp -v
mosquitto_pub -h 127.0.0.1 -t /etsidi/iot/local/temp -m 21.3
```

Note in case you get "connection refused" error. As informed [here](https://mosquitto.org/man/mosquitto-conf-5.html), since v1.7 (2022) allow_anonymous defaulted to false. To set it back to true, edit Mosquitto configuration file (> sudo mousepad /etc/mosquitto/conf.d/mosquitto.conf ) adding these lines:


```python

allow_anonymous true
listener 1883 0.0.0.0
```


and restart Mosquitto (as service or not).

```shell
sudo service mosquitto restart
```

### Part 5.

If we ask any of our classmates for their IP address, we can subscribe and publish with their broker in the following way. In a terminal:

```shell
mosquitto_sub -h 192.168.2.14 -t /etsidi/iot/temp -v
```

In the other terminal:

```shell
mosquitto_pub -h 192.168.2.14 -t /etsidi/iot/temp -m "What's up"
```

Try exchanging messages like a chat. Use two terminals, one to send (publish) and one to receive (subscribe).


# Exercise 2: Python MQTT#

Now we are going to use a MQTT library called "paho.mqtt.client" to make our own program in Python, which will allow us to publish and subscribe, and execute actions depending on the received messages. This library provides several functions that we will see below.

All the information about the library can be found here:
[https://pypi.org/project/paho-mqtt/](https://pypi.org/project/paho-mqtt/)


### Part 1: Publish ###

Run the following example to post something:
Import the library:

```python

import paho.mqtt.client as mqtt  #import the client1

```

Add a variable to store the broker address (either the Raspberry IP or an external server):

```python

#broker_address="192.168.1.184" # Use the Raspberry Pi IP address
broker_address="test.mosquitto.org"
```

When connecting, there is a way to call a function (call-back functions). To do that, create a function to do something when connecting to the broker:

```python

def on_connect(client, userdata, flags, reason_code, properties):
    m="Connected flags: "+str(flags)+" result code: " +str(reason_code)+" client1_id: "+str(client)
    print(m)
```

You can do the same when publishing:

```python

def on_publish(client, userdata, mid, reason_codes, properties):
    print(“Message published”)
```

Then, create a MQTT client:

```python

client = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2)
```

And link the functions created to the event:

```python

client.on_connect = on_connect
client.on_publish = on_publish
```

Establish the connection:

```python

client.connect(broker_address, 1883, 60)
```
1883 is the default port, 60 refers to keep alive, the maximum period in seconds allowed between communications with the broker. If no other messages are being exchanged, this controls the rate at which the client will send ping messages to the broker

Now the most important thing. We need to activate the automatic package processing system: The Loop. If it is not activated, the data of the incoming network will not be processed and the data of the outgoing network can not be sent in a timely manner. There are several ways. Here we do it with "loop_start" and "loop_stop":

```python

client.loop_start()    #start the loop
client.publish("/etsidi/val",23) # Publicamos
client.disconnect()
client.loop_stop()
```

### Part 2: Subscribe ###

Now we are going to make a subscription:

Import:

```python

import paho.mqtt.client as mqtt

```

Create a function to do something when connecting to the broker:

```python
# The callback for when the client receives a CONNACK response from the server.
def on_connect(client, userdata, flags, reason_code, properties):
    if reason_code.is_failure:
        print(f"Failed to connect: {reason_code}. loop_forever() will retry connection")
    else:
        print(f"Connected flags: "+str(flags)+" result code: " +str(reason_code)+" client1_id: "+str(client))
        # Subscribing in on_connect() means that if we lose the connection and
        # reconnect then subscriptions will be renewed.
        client.subscribe("/etsidi/#")
```

```python

# A function can also be called when subscribing successfully
def on_subscribe(client, userdata, mid, reason_code_list, properties):
    # Since we subscribed only for a single channel, reason_code_list contains
    # a single entry
    if reason_code_list[0].is_failure:
        print(f"Broker rejected you subscription: {reason_code_list[0]}")
    else:
        print(f"Broker granted the following QoS: {reason_code_list[0].value}")
```

Create a function to do something (write on screen in this case) every time we receive a message:

```python

def on_message(client1, userdata, message):
    print("message received  "  ,str(message.payload.decode("utf-8")))

```

Create a MQTT client:

```python
client = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2)
```


Associate the functions for when we connect and when we receive a message:

```python
client.on_connect = on_connect
client.on_message = on_message
client.on_subscribe = on_subscribe

```

Establish the connection:

```python

client.connect("test.mosquitto.org", 1883, 60)
```

Create an infinite loop (be careful, it blocks the program!) to receive messages:

```python

client.loop_forever()
```

When using loop_forever() there nothing else we can do in our program, just execute the callback when a message is received.

### Part 3 ###

If we want to do other things, we can "loop_start()" and "loop_stop()", and put our code between them:

```python
client.loop_start()    
# Código
client.loop_stop()
```

For example:

```python

client.loop_start()    #start the loop
client.subscribe("/etsidi/#")
while True:
    time.sleep(1.5)
    print("Hola")

client.disconnect()
client.loop_stop()
```

Create your own loop inside start-stop, ask the user to enter a value and publish it. Do it recursively.
Subscribe also to a topic to be able to send and receive in the same program.

### Part 4 ###

Use the sensor board to publish values (e.g. temperature). Create the topics that are necessary. Send the values automatically every 2 sec, or when one of the buttons is pressed. Turn on an LED each time a message is received.



# Exercise 3: JSON and MQTT#

### Part 1 ###

Given the following JSON:

```json

'{"user":"myuser", "localization":"etsidi", "date": 1493041425, "measurements":[{"temp":25.2},{"humid": 54}]}'

```

Create a dictionary variable in Python with json.loads. 

```python

json_string = '{"user":"myuser", "localization":"etsidi", "date": 1493041425, "measurements":[{"temp":25.2},{"humid": 54}]}'
py_dict=json.loads(json_string)
```

Try to print its fields individually, for example: 

```python

mydict['user']

```

¿How do you change the value of "temp" or "humid"?

Now, create a dictionary in python with real values: obtain them from the SenseHat.

Note.- The date is indicated by what is called "timestamp": it indicates the number of seconds that have passed since the "Unix Epoch" (January 1, 1970, UTC).
In Python it can be obtained with the "time" library and

```python

time.time()
```

To obtain the date in a more readable format, you can use the "datetime" library and the function:

```python

datetime.datetime.fromtimestamp(ts).strftime('%Y-%m-%d %H:%M:%S')

```
To go from one to the other you can use the following website:
[https://www.epochconverter.com](https://www.epochconverter.com)


### Part 2 ###

Write two programs in Python and execute them in different terminals:

* One that reads the values of the board sensors (e.g. temperature), codes them in a JSON and sends them by MQTT. Use the previous functions.

* Another one to receive it and write its fields on the screen. Example:

```python

La temperatura es: 23,9 ºC
```

You can write the JSON directly and send it as a payload, or create a dictionary in Python, pass it to JSON with json.dumps, and send it.

Note.- When decoding, in Python 3 you must use ".decode ('utf-8'))". Example:

```python

py_dict=json.loads(msg.payload.decode('utf-8'))
```

### Homework: Part 3 ###

Create a function in Python that encodes the values of the board's sensors (e.g. temperature) and create a JSON with that information.

### Homework: Part 4 ###

Create a function that decodes the previous JSON and shows the values in the screen individually. Example:
	
```python

La temperatura es: 23,9 ºC
```

## OPTIONAL

### Retained messages. 

Use the --retain (-r) option when posting to topic1 (see documentation for more information). In another terminal, subscribe to topic1. Under normal conditions you should not receive anything, but as it was published with --retain, it does arrive. Try --retain and no --retain to see the difference.

To cancel a retained message just send a message with the same topic but empty (-n).