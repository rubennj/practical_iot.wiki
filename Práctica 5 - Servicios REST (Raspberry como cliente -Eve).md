# Presentación #

El objetivo de esta sesión práctica es familiarizarse con los servicios REST y con la librería de python “urllib” para publicar y consumir datos a través del protocolo http.
De esta manera, nuestra Raspberry podrá subir los datos obtenidos de sus entradas a un servidor REST. Estos datos podrán ser consultados fácilmente a través de cualquier navegador / aplicación.

![REST_Estructura.png](https://bitbucket.org/repo/AbBjrB/images/3925934991-REST_Estructura.png)

Para conseguir tener este esquema, se plantean unos ejercicios que debe desarrollar el alumno durante la sesión. El material, tanto hardware como software, del que dispone el alumno se describe a continuación.

## Descripción del servidor ##

Se ha montado un servidor REST en la URL que se indicará en clase. Se ha diseñado para soportar el siguiente ‘schema’ JSON:

```
#!json

{
    'ciudad': {
        'type': 'string',
        'minlength': 1,
        'maxlength': 10,
    },
    'identificador': {
        'type': 'string',
        'minlength': 1,
        'maxlength': 6,
        'required': True,
    },
    'tipo': {
        'type': 'string',
        'allowed': ["temp", "hum", "ilu"],
    },
    'fecha': {
        'type': 'datetime',
    },
    'valor': {
    	'type': 'float',
    	'required': True,
    }
}

```

Si introducimos la URL en un navegador, podemos acceder directamente a los datos en XML:

![REST_url1.png](https://bitbucket.org/repo/AbBjrB/images/1316359717-REST_url1.png)

Y navegar por los recursos almacenados (/medida/  y /medida/t001/):

![REST_url2.png](https://bitbucket.org/repo/AbBjrB/images/3441156978-REST_url2.png)

![REST_url3.png](https://bitbucket.org/repo/AbBjrB/images/2361575277-REST_url3.png)

A este servidor se puede acceder mediante los comandos GET, POST, DELETE, etc.

## Postman ##

Para probarlo, vamos a utilizar una extensión de “Chrome” llamada “Postman”. Se instala directamente desde las extensiones de “Chrome” (o en la Raspberry Pi, “Chromium”).

Ejemplos con “Postman” para obtener, añadir y modificar recursos:

- Obtener (método GET): introducimos la URL y le damos a send.

![REST_Postman_get1.png](https://bitbucket.org/repo/AbBjrB/images/130239067-REST_Postman_get1.png)

![REST_Postman_get2.png](https://bitbucket.org/repo/AbBjrB/images/4125724642-REST_Postman_get2.png)

- Añadir (método POST): Aquí es necesario añadir una cabecera para indicar el formato de lo que vamos a mandar, en este caso JSON: 'Content-Type: application/json'

![REST_Postman_post1.png](https://bitbucket.org/repo/AbBjrB/images/1470396565-REST_Postman_post1.png)

Y luego indicar los datos, bien en raw:

![REST_Postman_post2.png](https://bitbucket.org/repo/AbBjrB/images/2558615744-REST_Postman_post2.png)

Bien gracias al formulario (x-www-form-urlencoded en este caso):

![REST_Postman_post3.png](https://bitbucket.org/repo/AbBjrB/images/3196669872-REST_Postman_post3.png)

- Borrar (método DELETE): para borrar un ítem tenemos que utilizar el campo “id” y el campo “etag”, para asegurarnos de que no lo borramos por accidente. Para ello, en la URL añadiremos el “id” (ip:5000/medida/id). Y añadiremos un campo en la cabecera: IF-Match = etag. El etag lo obtenemos haciendo un GET, o nos lo devuelve cada vez que hacemos un POST.

![REST_Postman_delete1.png](https://bitbucket.org/repo/AbBjrB/images/3452752153-REST_Postman_delete1.png)

- Modificar (método PATCH): finalmente, si queremos modificar un campo, podemos usar el método PATCH. Para ello usaremos las cabeceras “If-Match” y “Content-Type” igual que hemos hecho anteriormente, y en “body” añadiremos los parámetros que queramos modificar, por ejemplo:

```
#!JSON

{“valor”: 11}
```

A través del formulario integrado de “Postman”.

![REST_Postman_patch1.png](https://bitbucket.org/repo/AbBjrB/images/3874536755-REST_Postman_patch1.png)

# Ejercicio 0: http #

Navegar por los recursos:

http://ip_address:5000/

http://ip_address:5000/medida/

http://ip_address:5000/medida/una_medida_cualquiera/


# Ejercicio 1: Postman #

* Identificar qué son los distintos parámetros de “Postman”: headers, body, methods, etc. 

* Subir un recurso y modificarlo posteriormente. 

* Indicar cuál es el identificador único del recurso.


# Ejercicio 2: Python - urllib - GET #

A continuación vamos a hacer lo mismo pero en uno de nuestros programas en Python. Para ello va-mos a utilizar la librería “urllib”. 

A continuación, se muestra un programa para obtener los recursos:


```
#!python

#!/usr/bin/python3
import http.client
import urllib.request
import urllib.parse
import json
import sys
import time

# Leemos la URL de la line de comandos,ej.: python3 ./demo-get.py http://127.0.0.1:5000/medida
api_url = sys.argv[1]

# Creamos un request con la URL
req = urllib.request.Request(api_url)

# Normalmente es necesario indicar el método que vamos a isar: GET, POST, DELETE, etc.
#req.get_method = lambda: "DELETE"

# Realizamos la petición
f = urllib.request.urlopen(req)

# Imprimimos el resultado
data=json.loads(f.read().decode('utf-8'))
print(json.dumps(data,indent=4,sort_keys=True))
# Para que salgan los acentos correctamente añadir ensure_ascii=False
#print(json.dumps(data,indent=4,sort_keys=True,ensure_ascii=False))
```

Ejecutar el programa y comprobar que lo que obtenemos es lo mismo que vemos a través del navegador.

# Ejercicio 3: Python - urllib  - POST y PATCH #

## POST ##

Ahora lo que vamos a hacer es subir un recurso. El recurso tiene que estar formado por: ciudad, iden-tificador, tipo, fecha y valor. El tipo puede ser: temp, hum o ilu. La fecha (datetime) puede ser timestamp o formato “D, d M Y H:i:s GMT” (“Tue, 02 Apr 2013 10:29:13 GMT”).

Añadiremos una cabecera y un cuerpo con los datos.


```
#!python

headers = {'Content-type': 'application/json; charset=utf-8'}
# Indicamos que el contenido va a ser json UTF-8

params = {"tipo": "temp",
      "identificador": "t002",
      "ciudad": "madrid",
      "fecha": "Mon, 09 May 2016 21:29:13 GMT",
      "valor": 30}
#Indicamos los valores que vamos a mandar

#Si queremos incluir la hora local, podemos hacerlo con:
# fecha_actual = datetime.datetime.now().strftime('%a, %d %b %Y %H:%M:%S GMT')
# e igualar "fecha" = fecha_actual

binary_data = json.dumps(params).encode('ascii')
# Lo codificamos en JSON

req = urllib.request.Request(api_url,binary_data,headers)
# Realizamos la petición de la forma URL, datos, cabecera.
```

## PATCH ##

A continuación, vamos a modificar un recurso existente (por ejemplo un valor de temperatura). Para indicar que vamos a modificar un recurso existente usamos PATCH. Notar que sólo podemos modificar un ítem del recurso, no todo el recurso. Para ello necesitamos el ID del recurso, y el etag (de manera que no podemos borrar por accidente).


```
#!python

api_url = "http://127.0.0.1:5000/medida/5910a757a67fff063bc8d6ff"
# En este caso la URL incluye el ID del recurso a modificar.

params = {"valor": 13}
binary_data = json.dumps(params).encode('ascii')

req = urllib.request.Request(api_url,binary_data)

#Esta es otra forma de añadir la cabecera:
req.add_header('If-Match','64761e90aca2c752a7a2aba550f089819842929b')
# If-Match quiere decir que el etag coincida

req.add_header('Content-type','application/json; charset=utf-8')

req.get_method = lambda: "PATCH"
# En este caso el método es PATCH
f = urllib.request.urlopen(req)
```

Comprobar en el navegador que hemos cambiado el valor de temperatura.

# Ejercicio 4: Python - urllib -  DELETE #

En este caso vamos a borrar un recurso.


```
#!python

api_url = "http://127.0.0.1:5000/medida/59108e18a67fff063bc8d6fe"
# En este caso la URL incluye el ID del recurso a borrar.

req = urllib.request.Request(api_url)

req.add_header('If-Match','eb2f468381f0901c51b3f3528a20e80168d0a0cd')
# Igual que antes necesitamos el etag.

req.get_method = lambda: "DELETE"
f = urllib.request.urlopen(req)
print(f.read().decode('utf-8'))
```

Comprobar que se ha borrado.

# Ejercicio 5 (Para entregar) # 

Escribir un programa que reciba los datos del servidor, y borre el más antiguo (dejando siempre al menos un dato en el servidor).

# Instalación del servidor #


Aquellos que lo deseen se pueden instalar el servidor en su propia Raspberry Pi. Para ello se proporcionan los ficheros necesarios en el repositorio. Estamos usando una librería llamada “Eve”.
Para montar el servidor hay que instalar EVE y Mongodb.

- MONGO


```
#!bash

sudo apt-get update
sudo apt-get install mongodb
sudo mkdir -p /data/db
sudo chown -R `id -un` /data/db
mongodb
```
Si da error diciendo que ya hay alguien usando el puerto, mirar que proceso es y eliminarlo:


```
#!bash

ps wuax | grep mongo
```

O también:


```
#!bash

sudo netstat -tulpn | grep :27017 (o el puerto que sea)
```


```
#!bash

sudo kill ps_number
```


- EVE-PYTHON


```
#!bash

sudo pip install eve
```


Para ejecutar, en terminales separados:

```
#!bash

# Lanzar la base de datos si no está ya lanzada
> mongod

#Lanzar Eve
> Python api.py

```

# CARRIOTS #

Consultar la API de carriots:
[https://www.carriots.com/documentation/api/data_management#](Link https://www.carriots.com/documentation/api/data_management#)

# Ejercicio 6: POST en Carriots #


Tal y como hicimos con el servidor anterior, usaremos “urllib” para mandar datos a nuestra cuenta de Carriots. Para ello necesitaremos crearnos una cuenta y crearnos un dispositivo. Además necesitamos la API KEY y el ID del dispositivo, que obtendremos a través de la web de Carriots:
My Settings > My Account > Full Privileges Apikey

Para ello usaremos las siguientes instrucciones:


```
#!python

#!/usr/bin/python3
import http.client
import urllib.request
import urllib.parse
import json
import time

# URL proporcionada por Carriots para enviar datos
api_url = http://api.carriots.com/streams

# ID de nuestro dispositivo (de la forma algo@user.user)
device = "*******"

# La APIKEY de cada uno
api_key = "8574875bv7b480bv748075”

# El tipo de contenido que vamos a mandar, en nuestro caso JSON
content_type = "application/json"     

# La fecha/hora en formato timestamp
timestamp = int(time.time())

# Los datos que vamos a subir. Podemos seguir el mismo schema que antes o utilizar uno cualquie-ra
mydata = {'tipo': 'temp',
      'identificador': 't003',
      'ciudad': 'Segovia',
      'fecha': 'hoy',
      'valor': 30}

# Los parámetros requeridos por Carrios: unos obligatorios y otros opcionales
params = {"protocol": "v2",
              "device": device,
              "at": timestamp,
              "data": mydata}
binary_data = json.dumps(params).encode('ascii')

# La cabecera, imprescindible el APIKEY
header = {"User-Agent": "raspberrycarriots", "Content-Type": content_type,"carriots.apikey": api_key}

req = urllib.request.Request(api_url,binary_data,header)
f = urllib.request.urlopen(req)
print(f.read().decode('utf-8'))
```

Mandar un par de mensajes para tener datos en la cuenta.

# Ejercicio 7: GET en Carriots #

Podemos hacer peticiones a Carriots para recibir datos de proyectos, servicios o dispositivos. Eso sí, siempre necesitaremos indicar nuestra API KEY.
Ejemplo de petición de dispositivos (http://api.carriots.com/devices/):


```
#!python

api_url = "http://api.carriots.com/devices"
api_key = "8yt9y58gy94y8g5"  # Replace it

header = {"carriots.apikey": api_key}

req = urllib.request.Request(api_url,None,header)
#req.get_method = lambda: "GET"
f = urllib.request.urlopen(req)

data=json.loads(f.read().decode('utf-8'))
print(json.dumps(data,indent=4,sort_keys=True))
```


Si queremos mostrar los datos en vez de los dispositivos, debemos usar:


```
#!python

api_url = http://api.carriots.com/streams
```


Podemos usar parámetros para limitar el número de elementos recibidos (“max”) o el orden (“order”):


```
#!python

api_url = "http://api.carriots.com/streams?max=2&order=-1" # To get the 2 most recent streams
```


Haced pruebas accediendo a la información de Carriots de vuestra cuenta.


# Ejercicio 8: DELETE en Carritos (Para entregar) #

Utilizar el método Delete para eliminar datos en Carriots.

# Ejercicio 9: Alertas: Mandar un email al recibir un mensaje #

Puede ser útil recibir un aviso por email cuando ocurra un evento, por ejemplo cuando se abra una puerta. Podemos decirle a Carriots que nos mande un email cuando se reciba un mensaje.

-Crear un dispositivo

-Crear un Listener, en Rules Management > Wizard Create Listener > Send Email. Seleccionar Device en Entity Type.

![Carriots_alert_1.png](https://bitbucket.org/repo/AbBjrB/images/1330064783-Carriots_alert_1.png)

-Configurar el email

![Carriots_alert_2.png](https://bitbucket.org/repo/AbBjrB/images/859970132-Carriots_alert_2.png)

-Probarlo!

# Ejercicio 10: Alerta cuando se supere un umbral #

En este ejercicio subiremos datos de temperatura a nuestra cuenta de Carriots y crearemos una alerta para que nos mande un email, pero sólo cuando el valor de temperatura supere un umbral.

-En el dispositivo correspondiente, añadir una nueva “property” llamada "alarmFired" con el valor "false".

![Carriots_umbral_1.png](https://bitbucket.org/repo/AbBjrB/images/3605470466-Carriots_umbral_1.png)

-Supongamos que vamos a mandar datos del tipo {“temp”:21}

-Crear un “listener” nuevo, al que esta vez añadiremos los siguientes campos:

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


-Probarlo!