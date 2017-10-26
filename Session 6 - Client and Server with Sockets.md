The corresponding files for this session are in the directory **session6** into the [repository](link). It is possible to download the whole repository compressed in a Zip file or through “Downloads” button (in the left menu) or clone it in your own Git.

# Goal

The goal for this practical session is to use the Sockets interface for the development of client/server applications.

The milestone for this session is to have server into the Raspberry PI, which is the responsible for the communication with the board and sending the client's requests through the Internet, or in this particular case through the LAN (Local Area Network) of the laboratory. In our case, the client is another Raspberry but it could be any host in the same network. The client's requests will be of the style: to light on/off a LED, to read the temperature, to turn on/off a switch, to take a picture, etc.

The proposal scheme is the following:

![esquema-propuesto.png](https://bitbucket.org/repo/AbBjrB/images/1822679525-esquema-propuesto.png)

To achieve this scheme, the student must develop the following exercise during the session.

# Example: Remote Calculator

In the first place, before presenting the exercise to be developed, an example program of a
client-server application using Sockets of type stream is included to be tested by the student, both locally on their host (IP 127.0.0.1, localhost) and with another student in the same network (one student is the client and other student is the server).

It also proposes to the student the execution of certain very common commands in any Linux system, like Raspbian, to visualize the active communications.

The server program is responsible for receiving requests from a client, which sends
two integers. The server calculates the sum of both numbers and returns the result to the client, as shown in the following figure.

![esquema-calculadora.png](https://bitbucket.org/repo/AbBjrB/images/2999981133-esquema-calculadora.png)

To run the server and client program, the IP and port must be passed as parameters, for example:

```
#!python

python3 server.py 127.0.0.1 8000
```

The following diagram shows the calls to the system that perform both processes:

![flujo.png](https://bitbucket.org/repo/AbBjrB/images/2917399970-flujo.png)

It is possible to show all the active connections with the command **netstat**:

```
#!command
netstat -an | more

```

If you want to filter only the TCP connections, you have to add the -t option to the command; and the -u option for UDP.

Nota: Remember that in Linux it is possible to run “man netstat” in the terminal to get the whole information about the netstat command.

Por último, prueba con un compañero a que uno haga de servidor y otro de cliente. Averigua la IP de tu Raspberry con el mandato **ifconfig** y comprobad que ambos programas se comunican correctamente.

La librería utilizada en el código es **socket.py**, para más detalle se recomienda consultar la [documentación oficial](https://docs.python.org/3/library/socket.html).

# Ejercicio: Control remoto de la Raspberry mediante Sockets

Una vez entendido el funcionamiento de los Sockets, se pide (por parejas):

* Un alumno debe desarrollar el programa servidor y otro el cliente, de modo que el servidor reciba peticiones del
cliente para consultar la temperatura del sensor, encender un LED, leer el estado de los botones, o cualquier otra acción sobre la placa. 
* Los alumnos tendrán que definir un protocolo de comunicación para que cliente y servidor entienda los mensajes intercambiados. Por ejemplo, el cliente podría enviar "rt" al servidor si quiere leer la temperatura o "wb1" si quiere encender el botón 1.
* El programa servidor es el que debe realizar todas las comunicaciones con la Raspberry.