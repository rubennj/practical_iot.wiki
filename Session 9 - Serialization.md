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

# Exercise 1: JSON and MQTT#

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

# Exercise 2: Node-RED#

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

The next step is to publish. In the same way, we select a block "MQTT", but this time in Outputs. We configure it. But now we need some "trigger", that is, something that causes the message sending. We can put an "INJECT" block in inputs, which sends a timestamp. Or we can put a block of the raspberry pi ("RPI GPIO" in Raspberry_Pi) so that every time you change an entry a message is automatically sent. You can try with a button.

![NodeRED3.png](https://bitbucket.org/repo/AbBjrB/images/655914864-NodeRED3.png)

Remark.- Please note that you can have one terminal with mosquitto or your python program to subscribe to the topic you are publishing to, and verify the message is correct.

### Part 3 ###

Now use the json block to parse the info you receive:

![Node-RED-Lecture-3-Basic-nodes-and-flows-2.png](https://bitbucket.org/repo/kMKX5xR/images/325771219-Node-RED-Lecture-3-Basic-nodes-and-flows-2.png)

Then use this information to switch on and off a LED depending on the payload of the message. You may want to use the blocks SWITCH.

Create a JSON string and send it throught MQTT. You may want to use the blocks CHANGE, JOIN and RBE.


### Part 4 ###

Continue to investigate with the different possibilities that Node-RED has. For example, those who have twitter, you can send a tweet when an MQTT message arrives.