[**PRESENTATION SESSION 7 (PDF)**](https://bitbucket.org/abrunete/practical_iot/src/5e00d35cd9ea892fcc3f8f3cc6eebd83e7da675f/2017-2018/Session7/Session7_Concurrency.pdf?at=master)

The corresponding files for this session are in the directory **session7** into the [repository](https://bitbucket.org/abrunete/practical_iot/src/5e00d35cd9ea892fcc3f8f3cc6eebd83e7da675f/2017-2018/Session7/?at=master). It is possible to download the whole repository compressed in a Zip file or through “Downloads” button (in the left menu) or clone it in your own Git.

# Goal

The objective of this practical session is to use the main services for the development of multi-threaded applications through **threads** (light-weight processes) and the use of some synchronization mechanism.

The final goal is to develop a concurrent server in the Raspberry PI that communicates with the board and that attends the requests of several clients through the Internet. A thread must monitor the data of all the components of the board every X seconds (temperature, state of the LEDs, magnetic proximity sensor, ...) and carry out actions on them (for example, if the temperature reaches 28 degrees then that the three LEDs light up, ...).

The proposal scheme is the following:

![esquema-comunicaciones.png](https://bitbucket.org/repo/AbBjrB/images/4050407386-esquema-comunicaciones.png)

An example of a concurrent application can be found in the folder [session 7](https://bitbucket.org/abrunete/practical_iot/src/5e00d35cd9ea892fcc3f8f3cc6eebd83e7da675f/2017-2018/Session7/?at=master) of the repository.

To achieve this scheme, the student must develop the following exercise during the session.

# Exercise proposed

The code necessary to begin this exercise is the one made after completing the proposed exercise of the session 6.

It is requested:

* Modify the initial code so that the server can respond several clients concurrently, following the scheme shown in the following figure:

![esquema-threads.png](https://bitbucket.org/repo/AbBjrB/images/3714321299-esquema-threads.png)

The access to the board must be done in mutual exclusion, so it has to be protected through critical sections.

* Add a thread on the server that is responsible for monitoring the data on the board every 10 seconds. This monitoring consists of printing the data on the screen. In addition, this thread must carry out some automated action that combines the components of the board (for example, if it is detected that the magnetic proximity sensor (it could simulate a window) is closed and the temperature is less than 22 degrees, it could switch on a LED (simulating heating)), ...).

Nota: The client code should not need to be modified.

Read the [official documentation of the library threading of Python3](https://docs.python.org/3/library/threading.html).