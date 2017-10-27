[**PRESENTATION SESSION 6 (PDF)**](https://bitbucket.org/abrunete/practical_iot/raw/d9c4144d9514f20ab8140e86188b5b2688a33192/2017-2018/Session%206/Session6_Board_Sockets.pdf)

The corresponding files for this session are in the directory **session6** into the [repository](https://bitbucket.org/abrunete/practical_iot/src/d9c4144d9514/2017-2018/Session%206/?at=master). It is possible to download the whole repository compressed in a Zip file or through “Downloads” button (in the left menu) or clone it in your own Git.

# Goal

The goal for this practical session is to use the Sockets interface for the development of client/server applications.

The milestone for this session is to have server into the Raspberry PI, which is the responsible for the communication with the board and sending the client's requests through the Internet, or in this particular case through the LAN (Local Area Network) of the laboratory. In our case, the client is another Raspberry but it could be any host in the same network. The client's requests will be of the style: to light on/off a LED, to read the temperature, to turn on/off a switch, to take a picture, etc.

The proposal scheme is the following:

![proposal-scheme.png](https://bitbucket.org/repo/kMKX5xR/images/1687765520-proposal-scheme.png)

To achieve this scheme, the student must develop the following exercise during the session.

# Example: Remote Calculator

In the first place, before presenting the exercise to be developed, an example program of a
client-server application using Sockets of type stream is included to be tested by the student, both locally on their host (IP 127.0.0.1, localhost) and with another student in the same network (one student is the client and other student is the server).

It also proposes to the student the execution of certain very common commands in any Linux system, like Raspbian, to visualize the active communications.

The server program is responsible for receiving requests from a client, which sends
two integers. The server calculates the sum of both numbers and returns the result to the client, as shown in the following figure.

![remote-calculator.png](https://bitbucket.org/repo/kMKX5xR/images/574024715-remote-calculator.png)

To run the server and client program, the IP and port must be passed as parameters, for example:

```
#!python

python3 server.py 127.0.0.1 8000
```

The following diagram shows the calls to the system that perform both processes:

![client-server-flow.png](https://bitbucket.org/repo/kMKX5xR/images/4208462579-client-server-flow.png)

It is possible to show all the active connections with the command **netstat**:

```
#!command
netstat -an | more

```

If you want to filter only the TCP connections, you have to add the -t option to the command; and the -u option for UDP.

Nota: Remember that in Linux it is possible to run “man netstat” in the terminal to get the whole information about the netstat command.

Finally, test with another student to act as a server and another as a client. Find out the IP of your Raspberry with the **ifconfig** command and check that both programs communicate correctly.

The library used in the code is **socket.py**, for more detail it is recommended to consult the official documentation (https://docs.python.org/3/library/socket.html).

# Exercise: Remote control of the Raspberry through Sockets

Once understood how the Sockets work, it is requested (in pairs):

* One student must develop the server program and another the client, so that the server receives requests from the client such as reading the sensor temperature, switching on/off an LED, reading the status of the buttons, or any other action over the board.
* Students will have to define a communication protocol for client and server to understand the messages exchanged. For example, the client could send "rt" to the server if it is requesting the temperature value or "wb1" if it is requesting to turn on the button 1.
* The server program is the responsible for carrying out all the communications with the Raspberry.