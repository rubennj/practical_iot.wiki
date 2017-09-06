# Presentación #

En ciencias de la computación, la serialización (o marshalling en inglés) consiste en un proceso de codificación de un objeto en un medio de almacenamiento (como puede ser un archivo, o un buffer de memoria) con el fin de transmitirlo a través de una conexión en red como una serie de bytes o en un formato humanamente más legible como XML o JSON, entre otros. La serialización es un mecanismo ampliamente usado para transportar objetos a través de una red, para hacer persistente un objeto en un archivo o base de datos, o para distribuir objetos idénticos a varias aplicaciones o localizaciones.

Vamos a seguir con el mismo esquema de la práctica 3:
![Esquema P3.png](https://bitbucket.org/repo/AbBjrB/images/1976306926-Esquema%20P3.png)

En esta memoria se plantean unos ejercicios que el alumno debe desarrollar durante la sesión. En cualquier caso, **deberán estar terminados para la sesión siguiente**. El material, tanto hardware como software, del que dispone el alumno se describe a continuación.

# Material #
## Hardware ##
La maqueta inicial para esta asignatura está formada por los siguientes componentes:

* Raspberry Pi 3 Model B

* Placa de sensores y actuadores: botones, sensor de temperatura, sensor de apertura, LEDs.

## Software ##
Se trabajará con RASPBIAN JESSIE WITH PIXEL v4.x.

# Ejercicio 1: JSON #


En este primer ejercicio vamos a trabajar con JSON.

### Apartado 1 ###

Crear un JSON en Python con valores fijos. Por ejemplo:


```
#!python

{"usuario":"user", "localizacion":"etsidi", "fecha": 1493041425, "medidas":[{"temp:25.2},{"humedad": 54}]}

```

Nota.- La fecha se indica con lo que se llama “timestamp”: indica el número de segundos que han pasado desde el “Unix Epoch” (1 de enero de 1970, UTC). 
En Python se puede obtener con la librería “time” y 


```
#!python

time.time()
```


Para obtener la fecha en un formato más legible, se puede usar la librería “datetime” y la función: 

```python

datetime.datetime.fromtimestamp(ts).strftime('%Y-%m-%d %H:%M:%S')

```

Para pasar de uno a otro se puede usar la siguiente web:
[https://www.epochconverter.com](Link URL)

### Apartado 2 ###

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