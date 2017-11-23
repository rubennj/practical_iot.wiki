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


# Ejercicio 2: Protobuf #

En esta ejercicio vamos a utilizar “Protobuf”, una librería de serialización de Google. En primer lugar vamos a ver un ejemplo con una agenda, y a continuación el estudiante deberá realizar un ejemplo con la PCB proporcionada.

### Apartado 1 ###

Crear un archivo addressbook.proto como el que se proporciona en bitbucket ([\practica4\Archivo](https://bitbucket.org/rcedazo/cyp/src/f478e08e1798967d4be40e8a1ec4411ff375eff7/2016-2017/practica4/addressbook.proto?at=master)).

### Apartado 2 ###

Compilarlo con la utilidad “protoc”:

```
#!sh

protoc path/to/file.proto --proto_path=IMPORT_PATH --python_out=DST_DIR 
```

Esto nos generará un fichero .py
En nuestro caso:

```
#!sh

protoc addressbook.proto --python_out="."
```

Generará:
addressbook_pb2.py

### Apartado 3 ###

Se proveen dos archivos, "writemessage.py" y "readmessage.py" a modo de ejemplo de uso de protobuf.

Ambos archivos incluyen “import addressbook_pb2” para poder usar la librería generada por protobuf. De esta forma podemos usar las funciones de serialización y deserialización generadas para nuestros mensajes y paquetes definidos anteriormente.

**Archivo "writemessage.py"**

Sirve para pedirle al usuario que introduzca datos de una persona, los serializa y los guarda en un fichero.

Para ejecutar el programa hay que pasarle al programa un fichero (en binario) para que guarde los datos:

```
#!python

python3 writemessage.py ./myagenda
```

La función “PromptForAddress(person)” pide los datos al usuario definidos en el fichero .proto.

address_book = addressbook_pb2.AddressBook() crea un objeto address book.

address_book.ParseFromString( variable ) deserializa el contenido de variable (en este caso el contenido de un fichero - f.read()) para poder añadir más contactos a la agenda.

address_book.SerializeToString() serializa el contenido de addressbook.

**Archivo "readmessage.py"**

Igual que antes, para ejecutar el programa hay que pasarle al programa un fichero (en binario) para que cargue los datos de la agenda:

```
#!python

python3 readmessage.py ./myagenda
```

La función ListPeople(address_book) muestra por pantalla el contenido de la agenda (deserializada)

address_book = addressbook_pb2.AddressBook() crea un objeto address book.

address_book.ParseFromString(f.read()) lee el contenido del fichero y lo deserializa para llamar a la función ListPeople y que imprima los datos por pantalla.

Ejecutar los dos ficheros y familiarizarse con el código.

### Apartado 4 ###

Crear un archivo .proto con la siguiente estructura (el paquete se puede llamar Estacion):

* Mensaje: Medida

1. Nombre de la ciudad

1. Código postal

1. Valor float

1. Tipo de valor: Temperatura, Apertura, Pulsación, Luminosidad (este puede ser inventado)


* Mensaje: Historico

1. Varias Medidas

### Apartado 5 ###

Utilizar los archivos generados y los proporcionados por los profesores para transmitir un dato de tipo Medida entre un cliente y un servidor utilizando MQTT.