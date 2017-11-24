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

Create a function in Python that encodes the values of the board's sensors (temperature and aperture) and create a JSON with that information.

### Part 5 ###

Create a function that decodes the previous JSON and shows the values in the screen individually. Example:
	
```
#!python

La temperatura es: 23,9 ºC
```

### Part 6 ###

Create a program that reads the values of the board sensors (temperature and opening), codes them in a JSON and sends them by MQTT. Use the previous functions.