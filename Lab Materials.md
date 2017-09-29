Here you will find the materials used for the course.

![hardware.png](https://bitbucket.org/repo/AbBjrB/images/190655012-hardware.png)

# Hardware 

* Raspberry Pi 3 Model B ([Official Web](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/)).
* Module Raspberry Pi Camera V2 ([Info](https://www.raspberrypi.org/products/camera-module-v2/)), connected to the CSI port through a flexible cable.
* USB mouse and keyboard.
* HDMI-to-VGA adapter.
* VGA Monitor.
* 5V-USB power supply.
* 16GB Micro SD card.

The Raspberry is connected by Ethernet cable to the laboratory router, so it obtains a private IP by DHCP (similar to  192.168.1.X) within the Local Area Network of the laboratory. *Note: It also has WiFi, but for the first practices the Ethernet interface will be used*.

The operating system is Raspbian (already installed on the micro SD). All the necessary software packages for the development of the practices have been already installed, as well as the SSH connections (default user: pi, password: raspberry) and the required interfaces (1-Wire, ...). An [Installation Manual] (Installation Manual) has been developed which describes the steps required to install and configure all the Raspberry software in case you want to do it by your own.

## External board

A printed circuit board has been designed specifically for this course (it is the one that is shown in the photo on at the top of the page) that includes the following components:

* Temperature sensor DS18B20 (interfaz 1-wire) ([+info](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-11-ds18b20-temperature-sensing/ds18b20)).
* 3 LEDs (green, yellow and red).
* 2 buttons.
* Reed switch (Magnetic proximity sensor) ([+info](http://sg.rs-online.com/web/p/reed-switches/5308955/)).

All the board manufacture has been made in our department. The board has been designed in Eagle and is available in the repository so that anybody can make their own freely.

The board is connected to the GPIO ports ([guía de pines](https://es.pinout.xyz/)) of the Raspberry. The connection layout is shown in the following image: 
![Imagen Esquematico.png](https://bitbucket.org/repo/AbBjrB/images/188378439-Imagen%20Esquematico.png)

# Software 

Para el desarrollo de las prácticas se utiliza el lenguaje de programación Python (versión 3). 
En el [repositorio](https://bitbucket.org/rcedazo/cyp/src) está todo el código necesario para probar cada uno de los componentes de la placa de forma individual. Hay un archivo test.py que hace una llamada a cada uno de los archivos individuales para probarlo:

For the development of classes, the Python programming language (version 3) is used.
In the [repository] (https://bitbucket.org/rcedazo/cyp/src) is all the code necessary to test each of the components of the board individually. There is a test.py file that makes a call to each individual file to test it:

```
#!python

python3 test.py
```

If you have never programmed in Python, we recommend this [tutorial](http://docs.python.org.ar/tutorial/3/index.html).

## Graphic interface

The gui.py file is a graphical interface developed in Python with Tkinter. It's as simple as launching the program and checking that everything works:

```
#!command

python3 gui.py
```

![controlPanel.png](https://bitbucket.org/repo/AbBjrB/images/3651833101-controlPanel.png)