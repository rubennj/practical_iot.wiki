# REST Services (Raspberry as a server - Flask) #

[PRESENTATION (PDF)](https://bitbucket.org/abrunete/practical_iot/raw/3da58010ac9002bfe51f8277ef4ef73662019108/2017-2018/Session11-Flask/Session11_Flask.pdf)

## Introduction ##

The objective of this last practice is to program a REST server that communicates with the demo board and can read the value of each of the components (temperature, proximity sensor, etc.) and interact over them (turn on LED, activate button, take a picture, ...).

We will use Flask ([http://flask.pocoo.org/](http://flask.pocoo.org/)), a microframework for Python that allows to create our RESTful web services.

Also, in this practice, we will see two additional things:

* how to use **templates** in Python with **[Jinja2](jinja.pocoo.org)** to be able to show complete HTML pages.
* how to use the logging **[logging](https://docs.python.org/2/howto/logging.html)** to make a log of our application.

The scheme would be the following:

![Captura de pantalla 2017-05-16 a las 9.39.41.png](https://bitbucket.org/repo/AbBjrB/images/3799496610-Captura%20de%20pantalla%202017-05-16%20a%20las%209.39.41.png)

As it is shown in the scheme, the final objective is to integrate what we saw in the previous sessions. On the one hand, it is proposed to create a thread that is responsible for monitoring the data of our board every so often and that is responsible for sending such data to the platform IoT Carriots (seen in the previous session).

This practice describes the steps to create the Flask application. The rest is left as an exercise proposed to the student.

Let's start!

# My first Flask application #

Installing Flask on the Raspberry PI is very simple with the pip installer:

```
#!python

$pip install flask
```

Create the api.py file with the following code:

```
#!python

from flask import Flask
import datetime

app = Flask(__name__)

@app.route("/board")
def hello():
   now = datetime.datetime.now()
   timeString = now.strftime("%Y-%m-%d %H:%M")
   return "Hello board! Server time: " + timeString

if __name__ == "__main__":
   app.run(host='0.0.0.0', port=8080, debug=True)
```

Run the Flask application:

```
#!cmd

$python3 api.py 

```
Test the service with Postman. This is a GET method (by default) and the URL: http://IP:8080/board

# Library Jinja2 to show the HTML #

The Jinja2 library will be used to embed the Python code in an HTML page.

To do this, import the render_template library. Modify the previous file like this:

```
#!python

@app.route("/board")
def hello():
   now = datetime.datetime.now()
   timeString = now.strftime("%Y-%m-%d %H:%M")
   templateData = {
      'title' : 'Hello board!',
      'time': timeString
      }
   return render_template('main.html', **templateData)
```
The main.html file is the following:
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

# GET method to obtain the state of a LED #

Copy the code and modify the case else to obtain the state of a LED passed in the URL:

```
#!python

@app.route("/board/pin/<int:pin>", methods=['GET'])
def getPin(pin):
   try:
      GPIO.setup(pin, GPIO.IN)
      if GPIO.input(pin) == True:
         return "Pin number " + str(pin) + " is high!"
      # COMPLETE CODE CASE else

   except:
      return "There was an error reading pin " + str(pin) + "."
```

Test the service with Postman. URL: http://IP:8080/board/pin/22

# POST method to switch on a LED #

Import the library **request** to pass the parameter (value of the LED). Copy the code and modify the case **else** to switch on/off an LED:

```
#!python
@app.route("/maqueta/pin/<int:pin>", methods=['POST'])
def setPin(pin):
	value = request.form['value']
	# value can be 0 or 1 to set to high/low
	try:
		GPIO.setup(pin, GPIO.OUT)
		if int(value) == 1:
			GPIO.output(pin, True)
		# COMPLETE CODE CASE else

		return "OK"
	except:
		return "There was an error setting pin " + str(pin) + " to ." + str(value)

```
Test the service with Postman. URL: http://IP:8080/board/pin/22 and pass in the body the parameter value with 0 or 1.

# Library to send JSON #

Import the library **jsonify**. The way to return a JSON is as follows:

```
#!python
	data = {
		'key1' : value1,
                'key2' : value2
	}
	return jsonify(results=data)
```

# Logging #

First, to use the library **logging** you have to make the corresponding import. A log file will be used, with a specific format and configured to rotate when it reaches a maximum size:

```
#!python
import logging
from logging.handlers import RotatingFileHandler
```

Add the following code:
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
Finally, add the calls to app.logger.method('...') where appropriate and see that the log messages are output by console and recorded in the file.