Here you can find all the steps you need to install the software on your own Raspberry, in case you want:

# Install operating system

[NOOBS](https://www.raspberrypi.org/downloads/noobs/) is a simple installer of the operating system containing Raspbian. Download it from the web and burn it to the microSD.

Once saved on the microSD card, place the microSD in the Raspberry and turn it on. Configure the network (WiFi or network cable) and update the system. To do this, run the following from a terminal:

```
#!python

sudo apt-get update
sudo apt-get upgrade
```

# Activate PiCamera

Once the camera is connected, it must be activated. To do this, from a terminal, execute the following, locate the camera and activate it ("Enabled"):

```
#!python

sudo raspi-config

```

Be careful when inserting the module into the board. Here we leave you a [tutorial](https://www.raspberrypi.org/learning/getting-started-with-picamera/) on how to do it.

# Activate SSH

If you want to access the Raspberry remotely, without the need of a monitor, keyboard and mouse, enable the SSH server and access through another device. To activate it, execute the following, locate the SSH and activate it ("Enabled"):

```
#!python

sudo raspi-config

```

Para acceder a la Raspberry en remoto, ejecuta lo siguiente (usuario pi y password 192.168.1.107):

```
#!python

ssh pi@192.168.1.107
```

# Activar Interfaz 1-Wire para el sensor de temperatura

Para habilitar la interaz one-wire GPIO hay añadir la siguiente línea en el archivo /boot/config.txt y después reiniciar la Raspberry Pi:

```
#!python

dtoverlay=w1-gpio
```

También se puede habilitar la interfaz sobre la marcha, cuando sea necesario:

```
#!python

sudo modprobe w1-gpio

```
Tras realizar una de las dos acciones anteriores, se pueden ver los dispositivos conectados al BCM4 con:

```
#!python

ls /sys/bus/w1/devices/

```

# Instalar MQTT

```
#!command

sudo pip install paho-mqtt
sudo pip3 install paho-mqtt

sudo apt-get install mosquitto
sudo apt-get install mosquitto mosquitto-clients
```

# Instalar PROTOBUFFER

* Descargar Protocol Buffers desde [https://github.com/google/protobuf](https://github.com/google/protobuf) o directamente: [https://www.dropbox.com/s/qdrl4kx7vy6yar0/protobuf-master.zip?dl=0](https://www.dropbox.com/s/qdrl4kx7vy6yar0/protobuf-master.zip?dl=0)

* Primero hay que compilar protoc. Seguir instrucciones en /src/README.md

```
#!command

$ sudo apt-get install autoconf automake libtool curl make g++ unzip
$ ./autogen.sh
$ ./configure
$ make
$ sudo make install
$ sudo ldconfig # refresh shared library cache.

```

* Luego hay que instalar el binding para python. Seguir instrucciones en /python/README.md

```
#!command

$ python3 setup.py build
$ python3 setup.py test
$ sudo python3 setup.py install
```

* Para comprobar, ejecutar:

```
#!python

$ protoc --version

```

* Para comprobar ejecutar el siguiente ejemplo:

Crear archivo “addressbook.proto”:

```
#!python

syntax="proto3";

package message;

message Person {
   string name = 1;
   string email = 2;
}
message AddressBook{
   repeated Person person = 1;
}
```

Compilar:

```
#!python

$ protoc addressbook.proto --python_out="."

```

Crear archivo “AddressBookTest.py”:


```
#!python

#! /usr/bin/python3

import addressbook_pb2

address_book = addressbook_pb2.AddressBook()

john = address_book.person.add()
john.name = "John"
john.email = "john@abc.com"

drake = address_book.person.add()
drake.name = "Drake"
drake.email = "drake@abc.com"

for person in address_book.person:
    print ("Hello", person.name)
    print ("Your email will be ", person.email)
```

Ejecutar:

```
#!python3

$ python3 AddressBookTest.py

```

Info: http://osdevlab.blogspot.com.es/2016/03/how-to-install-google-protocol-buffers.html