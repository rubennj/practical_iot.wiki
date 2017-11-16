# Presentación #

The objective of this session is to use the MQTT protocol for sending and receiving data between different systems.
In this way, our system (Raspberry Pi), acting as "publisher", will be able to share the data obtained through its I/O with different clients simultaneously. In the same way, acting as "subscriber", it can receive data from various Internet entities.

![Esquema P3.png](https://bitbucket.org/repo/AbBjrB/images/1976306926-Esquema%20P3.png)

En esta memoria se plantean unos ejercicios que el alumno debe desarrollar durante la sesión. En cualquier caso, deberán estar terminados para la sesión siguiente. El material, tanto hardware como software, del que dispone el alumno se describe a continuación.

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

Como hemos visto, para implementar una comunicación publish-subscribe necesitamos un bróker. Para ello podemos construirnos nosotros uno, o utilizar alguno que ofrezca servicios gratuitos. En un primer momento vamos a utilizar brókers gratuitos que proporciona el propio Mosquitto, Eclipse IoT o hivemq:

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

### Apartado 2.

Suscribirse únicamente a alguno de los topics que hemos recibido anteriormente.

### Apartado 3.

Abrir otro terminal. Utilizar un terminal para publicar, y otro para subscribirse. Crear un topic de su elección, por ejemplo “/etsidi/cyp/temp”
En un terminal ejecutar:

```
#!shell

mosquitto_sub -h test.mosquitto.org -t /etsidi/cyp/temp -v
```

Y en el otro terminal:

```
#!shell

mosquitto_pub -h test.mosquitto.org -t /etsidi/cyp/temp -m 21.3

```

### Apartado 4. 

Ahora vamos a montar nuestro propio bróker en nuestra Raspberry Pi. Esto es inmediato, porque al instalar mosquitto en la Raspberry Pi, instalamos un bróker que se ejecuta automáticamente en el puerto 1883 al iniciar la Raspberry. De manera que podemos hacer lo mismo que antes, pero sin el host:
En un terminal:

```
#!shell

mosquitto_sub -t /etsidi/cyp/temp -v
```

Y en el otro terminal:

```
#!shell

mosquitto_pub -t /etsidi/cyp/temp -m 21.3
```

### Apartado 5. 

Si le pedimos la IP a cualquiera de nuestros compañeros, podemos suscribirnos y publicar con su broker, de la siquiente manera:
En un terminal:

```
#!shell

mosquitto_sub -h 192.168.2.14 -t /etsidi/cyp/temp -v

```

Y en el otro terminal:

```
#!python

mosquitto_pub -h 192.168.2.14 -t /etsidi/cyp/temp -m 28.2

```

Probad a intercambiar mensajes como si se tratara de un chat.


# Ejercicio 2: Python MQTT#

Ahora vamos a utilizar una librería de mqtt llamada “paho.mqtt.client” para hacer nuestro propio programa en Python, el cual nos permitirá publicar y suscribir, y ejecutar acciones con los mensajes recibidos. Esta librería proporciona varias funciones que veremos a continuación.

Toda la información sobre la librería la podéis encontrar aquí:
[https://pypi.python.org/pypi/paho-mqtt/1.2.2#external-event-loop-support
](Link URL)


### Apartado 1 ###

Ejecutar el siguiente ejemplo para publicar algo:
Importación:

```
#!python

import paho.mqtt.client as mqtt  #import the client1

```

Creamos una función para hacer algo al conectarnos al bróker:

```
#!python

def on_connect(client, userdata, flags, rc):
    m="Connected flags: " + str(flags) + " result code: " + str(rc) + " client1_id: " + str(client)
    print(m)
```


Dirección del broker (IP de nuestra Raspberry o Servidor externo):

```
#!python

#broker_address="192.168.1.184" # Use the Raspberry Pi IP address
broker_address="iot.eclipse.org"
```


Creamos un cliente de MQTT:

```
#!python

client = mqtt.Client()
```


Asociamos las funciones para cuando nos conectemos y recibamos un mensaje:

```
#!python

client.on_connect = on_connect
```


Realizamos la conexión:

```
#!python

client.connect(broker_address, 1883, 60)
```


Ahora viene lo más importante. Necesitamos activar el sistema automático de procesado de paquetes. Si no se activa, los datos de la red entrante no se procesarán y los datos de la red saliente no se pueden enviar de manera oportuna. Hay varias formas. Aquí lo hacemos con “loop_start” y “loop_stop”:

```
#!python

client.loop_start()    #start the loop
client.publish("/etsidi/val",23) # Publicamos
client.disconnect()
client.loop_stop()
```

### Apartado 2 ###

Ahora vamos a suscribirnos:

Importación:

```
#!python

import paho.mqtt.client as mqtt

```

Creamos una función para hacer algo al conectarnos al bróker:

```
#!python

# The callback for when the client receives a CONNACK response from the server.
def on_connect(client, userdata, flags, rc):
    print("Connected with result code "+str(rc))

    # Subscribing in on_connect() means that if we lose the connection and
    # reconnect then subscriptions will be renewed.
    client.subscribe("/etsidi/#")
```


Creamos una función para hacer algo (escribir por pantalla en este caso) cada vez que recibimos un mensaje:

```
#!python

def on_message(client1, userdata, message):
    print("message received  "  ,str(message.payload.decode("utf-8")))

```


Creamos un cliente de MQTT:

```
#!python

client = mqtt.Client()
```


Asociamos las funciones para cuando nos conectemos y recibamos un mensaje:

```
#!python

client.on_connect = on_connect
client.on_message = on_message
```


Realizamos la conexión:

```
#!python

client.connect("iot.eclipse.org", 1883, 60)
```


Creamos un bucle infinito para recibir los mensajes:

```
#!python

client.loop_forever()
```

### Apartado 3 ###

Vemos que la forma de operar es entre:

```
#!python
client.loop_start()    
# Código

client.loop_stop()
```

Crear vuestro propio bucle dentro de start-stop, pedirle al usuario que introduzca un valor y publicarlo. Hacedlo de forma recursiva.
Suscribiros también a un topic para ser capaces de enviar y recibir en el mismo programa.

### Apartado 4 ###

Utilizar la placa de sensores para publicar los valores. Crear los topics que sean necesarios. Enviad los valores automáticamente cada 2 seg, o cuando se pulse uno de los botones. Encended un LED cada vez que se recibe un mensaje.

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