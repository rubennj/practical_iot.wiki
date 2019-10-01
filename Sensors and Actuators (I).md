# GPIO #
The objective of this session is to use the GPIO (General Purpose Inputs Outputs) pins to connect sensors and actuators. As we have previously seen we have several communications ports on our raspberry pi. On this lesson we are going to center on the 40 pin connector which provides digital interfaces to connect custom hardware. 
At the simplest level, you can think of them as switches that you can turn on and off, if they are inputs, or that the Pi can turn on and off, if they are output. GPIO can be configured as inputs, outputs or as an alternate functions. Almost all of the GPIO pins have alternate functions (for example, the I2C or SPI are alternate functions). Examples of inputs are buttons and examples of outputs are LEDs.
The gpiozero library have many tools that allow to access to a lot of different inputs and outputs. It has a hierarchical structure where a device can be an input or an output. Then both are divided further more into different categories until the final layer which contains the physical devices. 

 ![1.png](https://bitbucket.org/repo/kMKX5xR/images/1005674089-1.png)

# Exercise 1: LED example. #
In this exercise we are going to get familiar with the use of GPIOZero for LEDs. In particular, we have to write a code that turn a LED during 5 seconds and then turn them off. The LED that should be turn on is the yellow LED is are presented in the available board (see image).

 ![2.png](https://bitbucket.org/repo/kMKX5xR/images/3761075428-2.png)

The circuit diagram of this board is also available (see image):

![3.png](https://bitbucket.org/repo/kMKX5xR/images/3346056504-3.png)

First you will need to import the modules and libraries needed to control the GPIO pins on the Raspberry Pi.

```
#!python

from gpiozero import LED
from time import sleep
```

Then we need to set up the pin that the LED connects to on the Raspberry Pi. Please, take into account that GPIOZero library uses Broadcom (BCM) pin numbering for the GPIO pins, as opposed to physical (BOARD) numbering (in this case the BOARD numbering would be 11, 13 or 15). Unlike in the RPi.GPIO library, this is not configurable.

![githubpin.jpg](https://bitbucket.org/repo/kMKX5xR/images/1999565159-githubpin.jpg)
source:Github.com

```
#!python

led = LED(pin)
```

We should use the functions on() and off() to turn on and off  the LED. Sleep command makes the program wait for a certain number of seconds and then we turn the LEDs off.

# Exercise 2: Light Sensor Example. #

In this exercise we are going to get familiar with the use of GPIOZero for LightSensor. In particular, we have to write a code that read continuously a LDR signal and print each 2 seconds the illumination condition “light” or “dark” depending on if the LDR is higher or lower than the threshold value of the light sensor.
An LDR is a component that has a (variable) resistance that changes with the light intensity that falls upon it. This allows them to be used in light sensing circuits. This is an analog sensor but we can connect it to a digital pin with the help of a capacitor. The value chosen for the capacitor is 1uF. Please, make sure you have the negative pin of the capacitor in the negative rail.

 ![4.png](https://bitbucket.org/repo/kMKX5xR/images/2799511337-4.png)

As the capacitor gradually charges, the voltage that passes through the circuit and to the GPIO pin rises. Once the capacitor is charged to a certain point, it's voltage rises above 2 volts and the Raspberry Pi will sense that GPIO pin is HIGH. If the resistance of the sensor increases, the capacitor will charge more slowly and the circuit will take more time to reach 2 volts. The LRD value given by the library is calculating depending on how long it takes for pin to turn high.

First you will need to import the modules and libraries needed to control the GPIO pins on the Raspberry Pi.

```
#!python

from gpiozero import LightSensor
from time import sleep
```

Then we need to set up the pin that the LDR connects to on the Raspberry Pi.
ldr = LightSensor(pin)

Now we have to write a code that read continuously a LDR signal and print each 2 seconds the illumination condition “light” or “dark” depending on if the LDR is higher or lower than the threshold value of the light sensor.

# Exercise 3: Buttom and LED #
The next code is used to turn on a LED each time a buttom is pressed. Complete the code (xxxxx) given the connections shown in the next figure, in which a LED and a buttom are connected to a Raspberry Pi. Run the code and verify that is working properly.

![Buttom_Exercise_4.png](https://bitbucket.org/repo/kMKX5xR/images/2732858587-Buttom_Exercise_4.png)
NOTE: resistor value is 220 Ohms


```
#!python

from gpiozero import LED, Buttom
led=LED(xxxxxx)
buttom=Buttom (xxxxxx)

while True:
buttom. when_pressed=xxxxxx
buttom.when_released=led.off
```




# Pi camera #

To use a camera in our Raspberry Pi we have two options. First one is to connect a USB camera and the other using a CSI camera. CSI stands for Camera Serial Interface. The new 8-megapixel Pi camera comes in two varieties: a standard visible light camera and an infrared-sensitive camera known as the Pi NoIR. We will use the first one.
 
![5.jpg](https://bitbucket.org/repo/kMKX5xR/images/3329637653-5.jpg)

First we need to enable the camera interface. After checking the enabled button and pressing Ok the Raspberry needs to reboot in order to load the required modules.

 ![6.png](https://bitbucket.org/repo/kMKX5xR/images/428673081-6.png)

To use our camera we are going to use the PiCamera python libraries. You can install them using this command. 

```
#!python

sudo apt-get install python3-picamera
```

To check if our camera is working correctly you can use the next command to obtain a snapshot from the camera. 

```
#!python

raspistill -o image.jpg
```


Now we are going to use it on a python program. 

```
#!python

from time import sleep
from picamera import PiCamera

camera = PiCamera()
camera.resolution = (1024, 768)
camera.start_preview()
# Camera warm-up time
for i in range(5)
	sleep(2)
	camera.capture('foo.jpg‘%i) 
camera.stop_preview()
```


The previous example is extracted from the PiCamera libs documentation. You can see more examples on this link.
http://picamera.readthedocs.io/en/release-1.12/recipes1.html

# Exercise 4: Working with Pi Camera #

Now, you should modify previous code to change the contrast of the image to a value of 40 and the brightness to a value of 60. Moreover you should try some effects available for the image acquisition:

 ![7.png](https://bitbucket.org/repo/kMKX5xR/images/963318847-7.png)

You can use the following instructions:

```
#!python

camera.brightness= Value
camera.image_effect = Effect 
```