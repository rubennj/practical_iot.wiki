# Presentación #

The objective of this session is to use the MQTT protocol for sending and receiving data between different systems.
In this way, our system (Raspberry Pi), acting as "publisher", will be able to share the data obtained through its I/O with different clients simultaneously. In the same way, acting as "subscriber", it can receive data from various Internet entities.

![Esquema P3.png](https://bitbucket.org/repo/AbBjrB/images/1976306926-Esquema%20P3.png)

In this tutorial students can find some exercises that they must develop during the session. In any case, they must be finished for the next session. The material, both hardware and software, available for the student is described below.

# Material #
## Hardware ##

The initial model for this subject is formed by the following components:

* Raspberry Pi 3 Model B

* Sensors and actuators board: buttons, temperature sensor, reed sensor, LEDs.

## Software ##
We will use RASPBIAN JESSIE WITH PIXEL v4.x.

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

Now we are going to test how "retained" messages work. Quit the subscriber. Publish a message with the "-r" flag. Then subscribe. You should receive the last published messaged (a retained message).

### Part 6. 

If we ask the IP to any of our partners, we can subscribe and publish with his/her broker, in the following way:
In one terminal:

```
#!shell

mosquitto_sub -h 192.168.2.14 -t /etsidi/iot/temp -v

```

In the other terminal:

```
#!python

mosquitto_pub -h 192.168.2.14 -t /etsidi/iot/temp -m 28.2

```

Try to exchange messages as if it were a chat. Use two terminals, one to send (publish) and one to receive (subscribe).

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

Create a function to do something when connecting to the broker:

```
#!python

def on_connect(client, userdata, flags, rc):
    m="Connected flags: " + str(flags) + " result code: " + str(rc) + " client1_id: " + str(client)
    print(m)
```

Add the broker address (either the Raspberry IP or an external server):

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

Associate the functions for when we connect and when we receive a message:

```
#!python

client.on_connect = on_connect
```


Establish the connection:

```
#!python

client.connect(broker_address, 1883, 60)
```
60 refers to keep alive, the maximum period in seconds allowed between communications with the broker. If no other messages are being exchanged, this controls the rate at which the client will send ping messages to the broker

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

Use the sensor board to publish values (i.e. temperature). Create the topics that are necessary. Send the values automatically every 2 sec, or when one of the buttons is pressed. Turn on an LED each time a message is received.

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
publish(topic, payload=None,0,True)
```

# Ejercicio 3: Node-RED#

Vamos a utilizar el programa Node-RED que viene preinstalado en las últimas versiones de Raspbian. Se encuentra en Programming -> Node-RED.

*Node-RED is a programming tool for wiring together hardware devices, APIs and online services in new and interesting ways. It provides a browser-based editor that makes it easy to wire together flows using the wide range of nodes in the palette that can be deployed to its runtime in a single-click.*

Al pinchar se abre una consola que carga el entorno. Cuando ha terminado de cargar nos proporciona la URL del interfaz. Copiamos la URL en el navegador y ya podemos usarlo.
Lo que queremos hacer es algo como en la figura siguiente:

![NodeRED1.png](https://bitbucket.org/repo/AbBjrB/images/3788252681-NodeRED1.png)

De la parte izquierda seleccionamos los bloques que queramos y lo arrastramos a la parte central. Pinchando en cada uno lo configuramos y finalmente damos a “deploy” (arriba a la derecha) y ejecutamos.

### Apartado 1 ###

El primer paso es subscribirse a un topic. Seleccionamos mqtt en inputs, y lo configuramos con el Server y el topic que queramos. Para visualizar los datos recibidos utilizamos un bloque “debug” de outputs. Cuando le demos a deploy, cada vez que alguien manda algo sale por pantalla.

![NodeRED2.png](https://bitbucket.org/repo/AbBjrB/images/3303540287-NodeRED2.png)


### Apartado 2 ###

El siguiente paso es publicar. De la misma forma, seleccionamos un bloque “mqtt” pero esta vez en Outputs. Lo configuramos. Y ahora necesitamos algún “trigger”, es decir, algo que provoque el envío. Podemos poner un bloque “incjet” en inputs, que envía un timestamp. O podemos poner un bloque de la raspberry pi (“rpi gpio” en Raspberry_Pi) para que cada vez que cambie una entrada se mande un mensaje automáticamente.

![NodeRED3.png](https://bitbucket.org/repo/AbBjrB/images/655914864-NodeRED3.png)

### Apartado 3 ###

Seguir indagando con las diferentes posibilidades que tiene Node-RED. Por ejemplo, aquellos que tengáis twitter, podéis enviar un tuit cuando llegue un mensaje MQTT.