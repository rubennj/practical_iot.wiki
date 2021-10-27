# Presentación #

The objective of this session is to use the MQTT protocol for sending and receiving data between different systems.
In this way, our system (Raspberry Pi), acting as "publisher", will be able to share the data obtained through its I/O with different clients simultaneously. In the same way, acting as "subscriber", it can receive data from various Internet entities.

![Esquema P3.png](https://bitbucket.org/repo/AbBjrB/images/1976306926-Esquema%20P3.png)

In this tutorial students can find some exercises that they must develop during the session. In any case, they must be finished for the next session. The material, both hardware and software, available for the student is described below.

# Material #
## Hardware ##

The initial model for this subject is formed by the following components:

* Raspberry Pi 3 / 4 / 400

* Sensors and actuators board: buttons, temperature sensor, reed sensor, LEDs, senseHAT.

## Software ##
We will use RASPBIAN last version available.


# Installations #

In the command line, type:
```
sudo pip3 install paho-mqtt

sudo apt-get install mosquitto
sudo apt-get install mosquitto mosquitto-clients
```


# Exercise 1: Mosquito broker/client #

In this exercise we are going to get familiar with the use of the commands that Mosquitto provides for the command line.

*Eclipse Mosquitto™ is an open source message broker that implements the MQTT protocol versions 3.1 and 3.1.1. MQTT provides a lightweight method of carrying out messaging using a publish/subscribe model.* 

As we have seen, to implement a publish-subscribe communication we need a broker. For this we can build one ourselves, or use a free one over the Internet. At first we will use free brokers provided by Mosquitto itself, Eclipse IoT or hivemq:

* test.mosquitto.org

* iot.eclipse.org

* broker.hivemq.com

### Part 1.

The first thing we will do is to subscribe to a topic. As we do not know the topics available, use a wildcard:

```
#!shell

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

```
#!shell

mosquitto_sub -h test.mosquitto.org -t /etsidi/iot/# -v
```

In the other terminal:

```
#!shell

mosquitto_pub -h test.mosquitto.org -t /etsidi/iot/temp -m 21.3

```
Try sending a string: Hola, and "Hola". Do quotes make any difference?

### Part 4. 

Now let's set up our own broker on our Raspberry Pi. This is immediate, because when installing mosquitto on the Raspberry Pi, we automatically install a broker that runs automatically on port 1883 when starting the Raspberry. So we can do the same as before, but without the host:
In a terminal:

```
#!shell

mosquitto_sub -t /etsidi/iot/local/temp -v
```

In the other terminal:

```
#!shell

mosquitto_pub -t /etsidi/iot/local/temp -m 21.3
```

This is equivalent to:
```
#!shell

mosquitto_pub -h 127.0.0.1 -t /etsidi/iot/local/temp -m 21.3
```


### Part 5.

If we ask any of our classmates for their IP address, we can subscribe and publish with their broker in the following way. In a terminal:

```
#!shell
mosquitto_sub -h 192.168.2.14 -t /etsidi/cyp/temp -v
```

In the other terminal:

```
#!shell
mosquitto_pub -h 192.168.2.14 -t /etsidi/cyp/temp -m 28.2
```

Try exchanging messages like a chat. Use two terminals, one to send (publish) and one to receive (subscribe).


### Part 6. Retained messages. 

Use the --retain (-r) option when posting to topic1 (see documentation for more information). In another terminal, subscribe to topic1. Under normal conditions you should not receive anything, but as it was published with --retain, it does arrive. Try --retain and no --retain to see the difference.

To cancel a retained message just send a message with the same topic but empty (-n).


### Part 7. Clean session.

By specifying "clean session" as false (-c, --disable-clean-session), if the client disconnects, the messages sent are saved in the broker and when it reconnects it receives them. You need to specify the id of the client (--id) and that the messages have qos 1 or 2 (both in publisher and subscriber).

Try it.

Note: "-q, --qos": Specify the quality of service to use for the message, from 0, 1 and 2. Defaults to 0.

### Part 8. Wills.

There is the possibility of telling the broker that if we disconnect, to send a message to a topic with a message. Try it.

Note: - Use --will-topic, --will-payload, etc.


# Exercise 2: Python MQTT#

Now we are going to use a MQTT library called "paho.mqtt.client" to make our own program in Python, which will allow us to publish and subscribe, and execute actions depending on the received messages. This library provides several functions that we will see below.

All the information about the library can be found here:
[https://pypi.python.org/pypi/paho-mqtt/1.3.1](https://pypi.python.org/pypi/paho-mqtt/1.3.1)


### Part 1 ###

Run the following example to post something:
Import the library:

```
#!python

import paho.mqtt.client as mqtt  #import the client1

```

Add a variable to store the broker address (either the Raspberry IP or an external server):

```
#!python

#broker_address="192.168.1.184" # Use the Raspberry Pi IP address
broker_address="iot.eclipse.org"
```

Create a MQTT client:

```
#!python

client = mqtt.Client()
```

When connecting, there is a way to call a function. To do that, create a function to do something when connecting to the broker:

```
#!python

def on_connect(client, userdata, flags, rc):
    m="Connected flags: " + str(flags) + " result code: " + str(rc) + " client1_id: " + str(client)
    print(m)
```

And ilnk the on_connect function to the event:

```
#!python

client.on_connect = on_connect
```


Establish the connection:

```
#!python

client.connect(broker_address, 1883, 60)
```
1883 is the default port, 60 refers to keep alive, the maximum period in seconds allowed between communications with the broker. If no other messages are being exchanged, this controls the rate at which the client will send ping messages to the broker

Now the most important thing. We need to activate the automatic package processing system. If it is not activated, the data of the incoming network will not be processed and the data of the outgoing network can not be sent in a timely manner. There are several ways. Here we do it with "loop_start" and "loop_stop":

```
#!python

client.loop_start()    #start the loop
client.publish("/etsidi/val",23) # Publicamos
client.disconnect()
client.loop_stop()
```

### Part 2 ###

Now we are going to make a subscription:

Import:

```
#!python

import paho.mqtt.client as mqtt

```

Create a function to do something when connecting to the broker:

```
#!python

# The callback for when the client receives a CONNACK response from the server.
def on_connect(client, userdata, flags, rc):
    print("Connected with result code "+str(rc))

    # Subscribing in on_connect() means that if we lose the connection and
    # reconnect then subscriptions will be renewed.
    client.subscribe("/etsidi/#")
```

Create a function to do something (write on screen in this case) every time we receive a message:

```
#!python

def on_message(client1, userdata, message):
    print("message received  "  ,str(message.payload.decode("utf-8")))
    #print("Message received:  " + msg.topic + " " + msg.payload.decode("utf-8"))

```

Create a MQTT client:

```
#!python

client = mqtt.Client()
```


Associate the functions for when we connect and when we receive a message:

```
#!python

client.on_connect = on_connect
client.on_message = on_message
```

Establish the connection:

```
#!python

client.connect("iot.eclipse.org", 1883, 60)
```

Create an infinite loop (be careful!) to receive messages:

```
#!python

client.loop_forever()
```

### Part 3 ###

We see that our code goes between "loop_start()" and "loop_stop()":

```
#!python
client.loop_start()    
# Código
client.loop_stop()
```

Create your own loop inside start-stop, ask the user to enter a value and publish it. Do it recursively.
Subscribe also to a topic to be able to send and receive in the same program.

### Part 4 ###

Use the sensor board to publish values (e.g. temperature). Create the topics that are necessary. Send the values automatically every 2 sec, or when one of the buttons is pressed. Turn on an LED each time a message is received.

### Part 5. 

Now we are going to test "retained" messages again. Do as before. Now use "retained=True" when publishing.

Publish function:
```
#!python
publish(topic, payload=None, qos=0, retain=False)
```
Use:
```
#!python
publish(topic, payload, 0, True)
```

### Part 6. 

Try to investigate how the "last will" option works. Have a look in:

[Paho documentation](https://www.eclipse.org/paho/clients/python/docs/)

[Mosquitto Web Page](https://mosquitto.org/man/mosquitto_pub-1.html)


# Exercise 3: JSON and MQTT#

### Part 1 ###

Given the following JSON:

```
#!json

'{"user":"myuser", "localization":"etsidi", "date": 1493041425, "measurements":[{"temp":25.2},{"humid": 54}]}'

```

Create a dictionary variable in Python with json.loads. Try to print its fields individually, for example: 

```
#!python

mydict['user']

```

¿How do you write the value of "temp" or "humid"?

Now, create a dictionary in python with real values.

Note.- The date is indicated by what is called "timestamp": it indicates the number of seconds that have passed since the "Unix Epoch" (January 1, 1970, UTC).
In Python it can be obtained with the "time" library and

```
#!python

time.time()
```

To obtain the date in a more readable format, you can use the "datetime" library and the function:

```python

datetime.datetime.fromtimestamp(ts).strftime('%Y-%m-%d %H:%M:%S')

```
To go from one to the other you can use the following website:
[https://www.epochconverter.com](https://www.epochconverter.com)

### Part 2 ###

Validate the JSON in an online "parser", for example:
[http://json.parser.online.fr](Link URL)
If you get an error, correct it.

### Part 3 ###

Write two programs in Python and execute them in different terminals:

* One to send the JSON as "payload" of an MQTT message

* Another one to receive it and write its fields on the screen.

You can write the JSON directly and send it as a payload, or create a dictionary in Python, pass it to JSON with json.dumps, and send it. Try both ways.

Note.- When decoding, in Python 3 you must use ".decode ('utf-8'))". Example:

```
#!python

py_dict=json.loads(msg.payload.decode('utf-8'))
```

### Part 4 ###

Create a function in Python that encodes the values of the board's sensors (e.g. temperature) and create a JSON with that information.

### Part 5 ###

Create a function that decodes the previous JSON and shows the values in the screen individually. Example:
	
```
#!python

La temperatura es: 23,9 ºC
```

### Part 6 ###

Create a program that reads the values of the board sensors (e.g. temperature), codes them in a JSON and sends them by MQTT. Use the previous functions.


# (OPTIONAL) Exercise 4: Node-RED# (OPTIONAL)

We will use the Node-RED program that comes pre-installed in the latest versions of Raspbian. It is in Programming -> Node-RED.

*Node-RED is a programming tool for wiring together hardware devices, APIs and online services in new and interesting ways. It provides a browser-based editor that makes it easy to wire together flows using the wide range of nodes in the palette that can be deployed to its runtime in a single-click.*

After executing the program a console comes up and loads the environment. When it has finished loading it provides us with the interface URL. Copy the URL in the browser and you're ready to use it.
What we want to do is something similar to the following picture:

![NodeRED1.png](https://bitbucket.org/repo/AbBjrB/images/3788252681-NodeRED1.png)

From the left side we select the blocks that we want and drag them to the central canvas. Clicking on each block allows us to configure it. When ready, click "deploy" (top right) to execute it.

### Part 1 ###

The first step is to subscribe to a topic. We select the "MQTT" block in inputs, and we configure it with the Server and the topic that we want. To visualize the received data we use a block "DEBUG" of outputs. When we click deploy, every time someone sends something, the message appears on the screen.

![NodeRED2.png](https://bitbucket.org/repo/AbBjrB/images/3303540287-NodeRED2.png)


### Part 2 ###

The next step is to publish. In the same way, we select a block "MQTT", but this time in Outputs. We configure it. But now we need some "trigger", that is, something that causes the message sending. We can put an "INCJET" block in inputs, which sends a timestamp. Or we can put a block of the raspberry pi ("RPI GPIO" in Raspberry_Pi) so that every time you change an entry a message is automatically sent. You can try with a button.

![NodeRED3.png](https://bitbucket.org/repo/AbBjrB/images/655914864-NodeRED3.png)

### Part 3 ###

Continue to investigate with the different possibilities that Node-RED has. For example, those who have twitter, you can send a tweet when an MQTT message arrives.