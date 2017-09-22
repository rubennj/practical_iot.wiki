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

El sistema operativo es Raspbian (ya instalado en la micro SD). Se han instalado todos los paquetes software necesarios para el desarrollo de las prácticas, así como también se han activado las conexiones por SSH (usuario por defecto pi con password raspberry) y las interfaces necesarias (1-Wire, ...). Se ha elaborado un [Manual de instalación](Manual de instalación) donde se describen los pasos necesarios para instalar y configurar todo el software de la Raspberry.

The operating system is Raspbian (already installed on the micro SD). All the necessary software packages for the development of the practices have been already installed, as well as the SSH connections (default user: pi, password: raspberry) and the required interfaces (1-Wire, ...). An [Installation Manual] (Installation Manual) has been developed which describes the steps required to install and configure all the Raspberry software in case you want to do it by your own.

## External board

Se ha diseñado una placa de circuito impreso específicamente para esta asignatura (es la que se ve en la foto) que incluye los siguientes componentes:

A printed circuit board has been designed specifically for this course (it is the one that is shown in the photo on at the top of the page) that includes the following components:

* Temperature sensor DS18B20 (interfaz 1-wire) ([+info](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-11-ds18b20-temperature-sensing/ds18b20)).
* 3 LEDs (green, yellow and red).
* 2 buttons.
* Reed switch (Magnetic proximity sensor) ([+info](http://sg.rs-online.com/web/p/reed-switches/5308955/)).

Toda la fabricación de las placas se ha realizado en nuestro departamento. 
El diseño de la placa se ha realizado mediante Eagle y está disponible en el repositorio para que quien quiera pueda hacerse las suyas propias libremente.

Esta placa va conectada al puerto GPIO ([guía de pines](https://es.pinout.xyz/)) de la Raspberry. El esquema de conexiones es el siguiente:
![Imagen Esquematico.png](https://bitbucket.org/repo/AbBjrB/images/188378439-Imagen%20Esquematico.png)

# Software 

Para el desarrollo de las prácticas se utiliza el lenguaje de programación Python (versión 3). 
En el [repositorio](https://bitbucket.org/rcedazo/cyp/src) está todo el código necesario para probar cada uno de los componentes de la placa de forma individual. Hay un archivo test.py que hace una llamada a cada uno de los archivos individuales para probarlo:

```
#!python

python3 test.py
```

Si no has programado nunca en Python, te recomendamos este [tutorial](http://docs.python.org.ar/tutorial/3/index.html).

## Interfaz gráfica

El archivo gui.py es una interfaz gráfica desarrollada en Python con Tkinter. Es tan simple como lanzar el programa y comprobar que todo funciona:

```
#!command

python3 gui.py
```

![controlPanel.png](https://bitbucket.org/repo/AbBjrB/images/3651833101-controlPanel.png)

¡Es el momento de comenzar con la [práctica 1](Práctica 1 - Cliente y servidor con Sockets)!