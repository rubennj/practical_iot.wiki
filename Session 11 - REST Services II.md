# REST Services (Raspberry as a server - Flask) #

## Introduction ##

El objetivo de esta última práctica es programar un servidor REST que se comunique con nuestra maqueta y pueda leer el valor de cada uno de los componentes (temperatura, sensor de proximidad, etc.) e interactuar sobre los mismos (encender LED, activar botón, tomar fotografía, ...).

Se va a utilizar Flask ([http://flask.pocoo.org/](http://flask.pocoo.org/)), un microframework para Python que nos permite crear nuestros servicios web RESTful.

Además, en esta práctica, vamos a ver dos cosas adicionales:

* cómo utilizar **templates** en Python con **[Jinja2](jinja.pocoo.org)** para poder mostrar HTML completas.
* cómo utilizar la librería **[logging](https://docs.python.org/2/howto/logging.html)** para hacer un log de nuestra aplicación.

El esquema es el siguiente:

![Captura de pantalla 2017-05-16 a las 9.39.41.png](https://bitbucket.org/repo/AbBjrB/images/3799496610-Captura%20de%20pantalla%202017-05-16%20a%20las%209.39.41.png)

Como se ve en el esquema, como objetivo final se plantea integrar lo visto en las anteriores sesiones. Por un lado, se propone crear un thread que se encargue de monitorizar los datos de nuestra placa cada cierto tiempo (tal y como se vio en la sesión 2) y que se encargue de enviar tales datos a la plataforma IoT carriots (visto en la anterior sesión).

En esta práctica se describen los pasos para crear la aplicación Flask. El resto se deja como ejercicio propuesto al alumno.

¡Comencemos!

# Mi primera aplicación con Flask #

Instalar Flask en la Raspberry PI es muy sencillo con el instalador pip:

```
#!python

$pip install flask
```

Crear el fichero api-cyp.py con el siguiente código:

```
#!python

from flask import Flask
import datetime

app = Flask(__name__)

@app.route("/maqueta")
def hello():
   now = datetime.datetime.now()
   timeString = now.strftime("%Y-%m-%d %H:%M")
   return "Hello maqueta! Hora del servidor: " + timeString

if __name__ == "__main__":
   app.run(host='0.0.0.0', port=8080, debug=True)
```

Ejecutar la aplicación flask:

```
#!cmd

$python3 api-cyp.py 

```
Probar con Postman el servicio. Es un método GET (por defecto) y la URL: http://IP:8080/maqueta

# Librería Jinja2 para mostrar HTML #

Se va utilizar la librería Jinja2 para incrustar el código Python en una página HTML.

Para ello, importa la librería render_template. Modifica el archivo anterior:

```
#!python

@app.route("/maqueta")
def hello():
   now = datetime.datetime.now()
   timeString = now.strftime("%Y-%m-%d %H:%M")
   templateData = {
      'title' : 'Hello maqueta!',
      'time': timeString
      }
   return render_template('main.html', **templateData)
```
El fichero main.html es el siguiente:
```
#!html

<!DOCTYPE html>
   <head>
      <title>{{ title }}</title>
   </head>

   <body>
      <h1>Hello, World!</h1>
      <h2>The date and time on the server is: {{ time }}</h2>
   </body>
</html>
```

# Método GET para obtener el estado de un LED #

Copia el código y modifica el caso else para obtener el estado de un LED pasado en la URL:

```
#!python

@app.route("/maqueta/pin/<int:pin>", methods=['GET'])
def getPin(pin):
   try:
      GPIO.setup(pin, GPIO.IN)
      if GPIO.input(pin) == True:
         return "Pin number " + str(pin) + " is high!"
      # COMPLETA CODIGO CASO else

   except:
      return "There was an error reading pin " + str(pin) + "."
```

Probar con Postman el servicio. URL: http://IP:8080/maqueta/pin/22

# Método POST para encender un LED #

Importa la librería request para pasar el parámetro (valor del led). Copia el código y modifica el caso else para encender/apagar un LED:

```
#!python
@app.route("/maqueta/pin/<int:pin>", methods=['POST'])
def setPin(pin):
	value = request.form['value']
	# value puede ser 0 o 1 para establecerlo a bajo/alto
	try:
		GPIO.setup(pin, GPIO.OUT)
		if int(value) == 1:
			GPIO.output(pin, True)
		# COMPLETAR CODIGO CASO else

		return "OK"
	except:
		return "There was an error setting pin " + str(pin) + " to ." + str(value)

```
Probar con Postman el servicio. URL: http://IP:8080/maqueta/pin/22 y pasar en el body el parámetro value con 0 ó 1.

# Librería para enviar JSON #

Importa la librería jsonify. La manera de devolver un JSON es la siguiente:

```
#!python
	data = {
		'key1' : value1,
                'key2' : value2
	}
	return jsonify(results=data)
```

# Logging #

En primer lugar, para utilizar la librería logging hay que hacer el import correspondiente. Se va a utilizar un fichero de log, con un formato específico y configurado para que rote cuando alcance un tamaño máximo:
```
#!python
import logging
from logging.handlers import RotatingFileHandler
```

Añadir el siguiente código:
```
#!python
if __name__ == "__main__":
   formatter = logging.Formatter("%(asctime)s - %(name)s - %(levelname)s - %(message)s")
   handler = RotatingFileHandler('log-api-cpy.log', maxBytes=10000, backupCount=2)
   handler.setLevel(logging.INFO)
   handler.setFormatter(formatter)
   app.logger.addHandler(handler)
   # Run
   app.run(host='0.0.0.0', port=8080, debug=True)

```
Finalmente, añadir las llamadas a app.logger.método('...') donde corresponda y ver que los mensajes de log salen por consola y se graban en el fichero.