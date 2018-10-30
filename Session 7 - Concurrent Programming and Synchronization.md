The corresponding files for this session are in the directory **session7** into the [repository](https://bitbucket.org/abrunete/practical_iot/src/master/2018-2019/Session7-Threads/). It is possible to download the whole repository compressed in a Zip file or through “Downloads” button (in the left menu) or clone it in your own Git.

# Goal

The objective of this practical session is to use the main services for the development of multi-threaded applications through **threads** (light-weight processes) and the use of some synchronization mechanism (lock, in this case).

The final goal is to have different threads in the same program that communicates with the board and execute different code. For example:
* A thread could monitor the data of all the components of the board every X seconds (temperature, state of the LEDs, magnetic proximity sensor, ...); 
* another thread could carry out actions over sensors (for example, if the temperature reaches 28 degrees then the three LEDs light up; 
* another thread could publish the information through MQTT every X minutes ...).
* ...

# First step

Two examples of concurrent applications can be found in the folder **session7** of the repository. So, the first step it to test these two examples and try to understand the code and the running.

# Exercise proposed

The scheme proposed is summarized in the next figure:



To achieve it, the student must develop the following exercise during the session. It is requested:

* Modify the initial code so that the server can respond several clients concurrently, following the scheme shown in the following figure:

The access to the board must be done in mutual exclusion, so it has to be protected through critical sections.

* Add a thread on the server that is responsible for monitoring the data on the board every 10 seconds. This monitoring consists of printing the data on the screen. In addition, this thread must carry out some automated action that combines the components of the board (for example, if it is detected that the magnetic proximity sensor (it could simulate a window) is closed and the temperature is less than 22 degrees, it could switch on a LED (simulating heating)), ...).

# Help

Read the [official documentation of the library threading of Python3](https://docs.python.org/3/library/threading.html).