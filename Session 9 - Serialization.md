# Introduction #

In computer science, serialization (or marshalling) is a process of coding an object in a storage medium (such as a file, or a memory buffer) in order to transmit it through a network connection as a series of bytes or in a humanly more readable format such as XML or JSON, among others. Serialization is a widely used mechanism to transport objects across a network, to store an object in a file or database, or to distribute identical objects to various applications or locations.

We will continue with the same scheme of the previous session:
![Esquema P3.png](https://bitbucket.org/repo/AbBjrB/images/1976306926-Esquema%20P3.png)

In this tutorial various exercises are proposed that the student must develop during the session. In any case, **they must be completed for the next session **. The material, both hardware and software, available to the student is described below.

# Materials#
## Hardware ##
The materials for this subject is formed by the following components:

* Raspberry Pi 3 Model B

* Sensor and actuator board: buttons, temperature sensor, opening sensor, LEDs.

## Software ##
We will work with RASPBIAN JESSIE WITH PIXEL v4.x.

# Exercises #

### Part 1 ###

Create a JSON in Python with fixed values. For example:

```
#!python

{"user":"myuser", "localization":"etsidi", "date": 1493041425, "measurements":[{"temp:25.2},{"humid": 54}]}

```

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
[https://www.epochconverter.com](Link URL)

### Part 2 ###

Validar el JSON en un “parser” online, por ejemplo:
[http://json.parser.online.fr](Link URL)
Si da algún error corregirlo.

### Apartado 3 ###

Escribir dos programas en Python para enviar el JSON como “payload” de un mensaje MQTT, recibirlo en otro terminal y escribir sus campos por pantalla.
Se puede escribir el JSON directamente y mandarlo como payload, o crear un diccionario en Python, pasarlo a JSON con json.dumps, y enviarlo.

Nota.- A la hora de decodificar, en Python 3 hay que usar “.decode('utf-8'))”. Ejemplo:

```
#!python

py_dict=json.loads(msg.payload.decode('utf-8'))
```


### Apartado 4 ###

Crear una función en Python que codifique los valores de los sensores de la placa (temperatura y apertura) y cree un JSON con esa información.

### Apartado 5 ###

Crear una función que decodifique el JSON anterior y muestre los valores por pantalla de forma individualizada. Ejemplo:
	

```
#!python

La temperatura es: 23,9 ºC
```


### Apartado 6 ###

Crear un programa que lea los valores de los sensores de la placa (temperatura y apertura), los codifique en un JSON y los envíe por MQTT.