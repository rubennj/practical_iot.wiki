The corresponding files for this session are in the directory **session7** into the [repository](https://bitbucket.org/abrunete/practical_iot/src/master/2018-2019/Session7-Threads/). It is possible to download the whole repository compressed in a Zip file or through “Downloads” button (in the left menu) or clone it in your own Git.

# Goal

The objective of this practical session is to use the main services for the development of multi-threaded applications through **threads** (light-weight processes) and the use of some synchronization mechanism (lock, in this case).

The final goal is to have different threads in the same program that communicates with the board and execute different code. For example:

* A thread could monitor the data of all the components of the board every X seconds (temperature, state of the LEDs, magnetic proximity sensor, ...); 
* another thread could carry out actions over sensors (for example, if the temperature reaches 28 degrees then the three LEDs light up; 
* another thread could publish the information through MQTT every X minutes;
* ...

# First step #

Two examples of concurrent applications can be found in the folder **session7** of the repository. So, the first step is to test these two examples and try to understand the code and the running.

# Exercise #

The scheme proposed is summarized in the next figure:

![schema-exercise-session7.png](https://bitbucket.org/repo/kMKX5xR/images/2956822399-schema-exercise-session7.png)

To achieve it, the student must develop the following exercise during the session. It is requested:

## Part 1: Thread "monitor" ##

* Add a thread that is responsible for monitoring the temperature on the board every 10 seconds. This monitoring consists of printing the temperature on the screen. **This thread must update the global variable**.

## Part 2: Thread "action" ##
 
* Add a thread that is responsible for carrying out some automated action every minute related to the temperature. For example, if the temperature is less than 22 degrees then switch on the red LED (simulating the heating) and if is higher than 28 degrees then switch on the green LED (simulating the air conditioner), etc. **This thread must read the global variable**.

## Part 3: Synchronization ##

* Synchronize with a **lock** the access from the previous threads to the global variable.

## Part 4: Thread "x" ##

* Add a thread which send or receive some data through MQTT.

# Help #

If you need a tutorial, please, read the [official documentation of the library threading of Python3](https://docs.python.org/3/library/threading.html).