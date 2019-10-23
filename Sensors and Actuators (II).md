# Raspberry Serial Protocol #

The 40-pin header provides access 3 different hardware serial ports:
* UART
* I2C
* SPI

UART is a computer hardware device for asynchronous serial communication in which the data format and transmission speeds are configurable. The electric signaling levels and methods are handled by a driver circuit external to the UART. A UART is usually an individual (or part of an) integrated circuit (IC) used for serial communications over a computer or peripheral device serial port. UART are formed by 3 fundamental lines: TX, RX y GND connected as follows. A particular characteristic of UART is that it uses TTL (transistor-transistor logic) which makes easier the communication of different devices without adapting voltages levels.

I2C is a serial protocol that uses only 2 bidirectional lines (SDA for data and SCL for clock). It was invented by Philips but other manufacturers have created compatible buses under other designations. It is widely used for attaching lower-speed peripheral to processors and microcontrollers in short-distance, intra-board communication. 

The design is a bus with a clock (SCL) and data (SDA) lines with 7-bit addressing. The bus has two roles for nodes: master and slave: 
* Master node – node that generates the clock and initiates communication with slaves.
* Slave node – node that receives the clock and responds when addressed by the master.

SPI was created by Motorola in the late eighties and one of its notable uses is the interface with SD memory cards. SPI devices communicate in full duplex mode using a master-slave architecture with a single master. The master device originates the frame for reading and writing. Multiple slave devices are supported through selection with individual slave select (SS) lines. The SPI bus specifies four logic signals: 
* SCLK: Serial Clock (output from master)
* MOSI: data output from master
* MISO: data output from slave
* SS: Slave Select (often active low, output from master)

# OLED monochrome screen #

We are going to use a small (0.96″ and 128×32 pixels) OLED (Organic Light-Emitting Diode) monochrome screen that connects through an I2C bus. The device has four pins: two are related to power (Vcc and GND) and two others are for the I2C interface (SDA and SCL). The display must be connected as presented in the following scheme.

![OLED_Esquema.png](https://bitbucket.org/repo/kMKX5xR/images/3177448428-OLED_Esquema.png)

The I2C interface is disabled by default so to use the I2C port we must enable in the Raspberry Pi configuration program in the same way that we have previously done it for the camera.

![I2C_Cofiguration.png](https://bitbucket.org/repo/kMKX5xR/images/1034427961-I2C_Cofiguration.png)

We are going to use a driver from Adafruit to interact with our display. We download it from github using git clone. If we have not installed it previously we can install it with the apt-get command. Then we build and install the driver using the setup.py Python script. Try this code in the shell terminal:


```
#!python

sudo apt-get install git
git clone https://github.com/adafruit/Adafruit_Python_SSD1306.git
cd Adafruit_Python_SSD1306
sudo python3 setup.py install

```

To use the driver we have to configure the I2C bus; We use the Python image library to create a binary image with the same resolution as the OLED screen. We write on the image using this library. Finally we write the image on the display memory and refresh the display. Run the following code in IDLE to write “Hello World!” in the OLED display as presented in the image.


```
#!python

import time
import Adafruit_SSD1306
import RPi.GPIO as GPIO
from PIL import Image
from PIL import ImageDraw
from PIL import ImageFont

# Raspberry Pi pin configuration:
RST = 24

# You can specify an explicit I2C bus number, for example
# with the 128x32 display you would use:
disp = Adafruit_SSD1306.SSD1306_128_32(rst=RST, i2c_bus=1)
# Initialize library.
disp.begin()
# Create blank image for drawing.
# Make sure to create image with mode '1' for 1-bit color.
width = disp.width
height = disp.height
image = Image.new('1', (width, height))
# Get drawing object to draw on image.
draw = ImageDraw.Draw(image)
# Draw a black filled box to clear the image.
draw.ellipse((0,0,width-1,height-1), outline=255, fill=0)
# Load default font.
font = ImageFont.load_default()
# Write two lines of text.
draw.text((45, 5), 'Hello',  font=font, fill=255)
draw.text((45, 15), 'World!', font=font, fill=255)

# Display image.
disp.image(image)
disp.display()

```

Previous code will show a message in the OLED display as presented in the following image:

![OLED_Ex1_30.jpg](https://bitbucket.org/repo/kMKX5xR/images/851030994-OLED_Ex1_30.jpg)


# Exercise 5: Working with OLED #

Now you should modify the code to show a different image, for example, the values of width and height of the display as presented in the following image. These values are the variables width and height presented in previous code. Thus, you should convert these variables, that are numbers, to string and concatenate them with the strings ‘Width:’ and ‘Height’ respectively.
To concatenate strings you can use the symbol “+”, as for example, ‘Hell’+’o’ is the same as ‘Hello’. To convert a number (given by the number_variable) to a string you can use 


```
#!python

str(number_variable)
```

Moreover, the text must be inside a rectangle. To draw a rectangle, you can use draw.rectangle in a similar way as draw.ellipse in previous code. The new code will show a message in the OLED display as presented in the following image (please, notice that the presented values can be different for you OLED display):
![OLED_Ex2_30.jpg](https://bitbucket.org/repo/kMKX5xR/images/3819879556-OLED_Ex2_30.jpg)


# Sensor HC-SR04 #

Ultrasonic sensors are used to sense object proximity using ultrasound reflection, similar to radar, by measuring the time it takes to reflect ultrasound waves between the sensor and a solid object. The device consist of one transmitter that emits a high frequency ultrasonic sound, one receiver that detects the ultrasonic sound that is reflected by the object and a control circuit that calculate the time difference between the signal being transmitted and received. For doing that, the sensor HC-SR04 has four pins: GND, Echo Pulse Output (ECHO), Trigger Pulse Input (TRIG), and Vcc (5V).

We power the sensor using 5V provided by the Raspberry Pi GPIO, and ground it using GND of the Raspberry Pi GPIO. We use the Raspberry Pi to send an input signal to the TRIG pin which triggers the sensor to send an ultrasonic pulse. The pulse waves bounce off any nearby objects and some are reflected back to the sensor. 
ECHO will be 0V until the sensor is triggered. In this moment, ECHO is set 5V until the return pulse is detected by the sensor receiver. Thus, the script must therefore measure the pulse duration of ECHO at high level (Time) and calculate distance (Distance) from this value. Taking into account the sound speed (343 m/s), the distance in cm must be calculated as:

Distance=(34300/2)*Time

IMPORTANT: The sensor output ECHO is rated 5V. However, the input pin of the Raspberry Pi is rated 3.3V. To avoid damaging the port, we need to use a voltage divider circuit, consisting of two resistors, to lower the sensor output voltage to values the Raspberry Pi can handle. The values for the resistors are 1kOhms for R1 and 2kOhms for R2.
The connection scheme is as follows:

![Sensor.png](https://bitbucket.org/repo/kMKX5xR/images/1378400387-Sensor.png)


# Exercise 6: Working with ultrasonic sensor #
Please, run the following code to print the distance from the sensor to some object. You must complete two lines of the code, the one that calculates the time ECHO is 5V, and the one that converts time to distance in cm.


```
#!python

import time 
import RPi.GPIO as GPIO

GPIO.setmode(GPIO.BCM) #BCM pin numbering

#pin numbering for Trigger and Echo
Trig = 17
Echo = 27

#Setup GPIO Pin Trig as OUT and GPIO Pin Echo as IN
GPIO.setup(Trig, GPIO.OUT)
GPIO.setup(Echo, GPIO.IN)

GPIO.output(Trig, False) #Turn off Trig
time.sleep(2*10**-6) #wait 2 microseconds
GPIO.output(Trig, True) #Turn on Trig
time.sleep(10*10**-6) #wait 10 microseconds
GPIO.output(Trig, False) #Turn off Trig

#start is the time when Echo is 1
while GPIO.input(Echo) == 0:
    start = time.time()

#end is the time when Echo is 0
while GPIO.input(Echo) == 1:
    end = time.time()

#Calculation of time in which Echo is 1 (diference between end and #start)
---INCLUDE CODE---

#Calculation of distance in cm (by following the equation previously #presented)
---INCLUDE CODE---

print (measurement)
GPIO.cleanup()

```

Please, compare this code with the code needed for perform a sensor measurement if using de DistanceSensor from GPIOZero library. You can look for information of this library in the Internet.

https://gpiozero.readthedocs.io/en/stable/recipes.html


# Exercise 7: Working with Sensor HC-SR04 and OLED #


Now you can connect the OLED device and the HC-SR04 sensor to show in the display the distance (in cm) of the sensor to an object. Write the code combining the previous scripts.

![OLED_Sensor.jpg](https://bitbucket.org/repo/kMKX5xR/images/3373239108-OLED_Sensor.jpg)


# Temperature  and humidity sensor #

DHT11 is a temperature and humidity sensor that uses a serial protocol not supported by the raspberry pi. However we can use low level software to emulate the serial protocol using common General purpose pins. We will connect the sensor as is shown in the figure. A 10 kOhm resistor is needed as pull up.

![DHT11.png](https://bitbucket.org/repo/kMKX5xR/images/23220080-DHT11.png)

Since the driver is written in c we will need to install some development tools to build it. We use git clone to download the code. And use a python script to build and install the driver. 


```
#!python

sudo apt-get install git build-essential python-dev
git clone https://github.com/adafruit/Adafruit_Python_DHT.git
cd Adafruit_Python_DHT
sudo python3 setup.py install
```


The following code uses the driver to access the information recovered by the sensor that should be set to one of the models supported by the library.


```
#!python

import Adafruit_DHT
sensor = Adafruit_DHT.DHT11
pin = 23
humidity, temperature = Adafruit_DHT.read_retry(sensor, pin)
if humidity is not None and temperature is not None:
   print('Temp={0:0.1f}*C  Humidity={1:0.1f}%'.format(temperature, humidity))
else:
   print('Failed to get reading. Try again!')
```


This code uses a Raspberry Pi with DHT sensor connected to GPIO23. To grab a sensor reading  it uses the read_retry method which will retry up to 15 times to get a sensor reading waiting 2 seconds between each retry. Sometimes you won't get a reading and the results will be null because Linux can't guarantee the timing of calls to read the sensor. 

# Example 8: Working with DHT11 #

Now you can connect the DHT11 sensor and a LED that turns on if the obtained temperature value is higher than a given value (for example: 26 degrees). Write the code combining the previous scripts.

# Motor DC #

Now we are going to learn how to use a DC motor with our Raspberry Pi. DC motors cannot be connected directly to our raspberry pi as they draw too much current. We need to use a motor driver. DC motor drivers are usually h-bridges, which are electronics circuits that can control a large power delivered to a load. They have the interesting property of allowing to reverse the direction of the current that goes through the load.  In the case of the DC motors this means that we can invert the rotation direction. In this example we are going to use the LM298 integrated circuit that contains 2 h-bridges on the same circuit. 

IMPORTANT: Note that we need a separate power source for our motor as it can draw too much current and destroy our raspberry pi power supply. The connection scheme is presented in next figure:

![Motor_Esquema.png](https://bitbucket.org/repo/kMKX5xR/images/793184600-Motor_Esquema.png)

To use the motor we are going to use the GPIOzero library. First we import the motor class. Then configure the h-bridge input pins. Which in this example are the pins 4 and 14. Next we enter into and endless loop where we move the motor forward and backward every 5 seconds. To control the speed of the motor we are going to use a technique called pulse width modulation (PWM). It consists on created a fast series of pulses with a varying duty cycle. Our load acts as a low pass filter and averages this signal. The greater duty cycle the greater the power delivered to the load. 

To create a PWM out in our Raspberry we use the PWMOutputDevice from the gpiozero library. We configure the library to output a pulse on port 17 with a frequency of 1kHz. To vary the duty cycle we use the speed.value which ranges between 0 and 1.In this example we must connect the enable pin to the pin 17
Run the following code to understand the motor and h-bridge driver performance.


```
#!python

from gpiozero import Motor
from gpiozero import PWMOutputDevice
from time import sleep

motor=Motor(forward=4,backward=14)
speed=PWMOutputDevice(17, frequency=1000)
speed.value=0.5 
while True:
    print('forward')
    motor.forward()
    sleep(5)
    print('backward')
    motor.backward()
    sleep(5)
 
```

# Exercise 9: Working with DC motor #

Please, vary the PWM duty cycle by modifying speed.value from 0.1 to 0.5.

![PWM_Motor.png](https://bitbucket.org/repo/kMKX5xR/images/3123131129-PWM_Motor.png)


# Exercise 10: Working with DC motor and DHT sensor #

Write a code that controls the PWM duty cycle of the DC motor depending on which is the temperature value obtained by the DTH11 sensor: The higher the temperature the greater the duty cycle. You should also print the temperature value to validate the code.


# MMA8452Q Accelerometer #

Accelerometers are devices that measure acceleration which is the rate of change of speed and direction. It can be positive or negative and involves the X, Y and Z axis (up/down, left/right, forward/back). The accelerometer may be used to detect movement or static orientation detection. Generally, accelerometers contain capacitive plates internally. Some of these are fixed, and others move internally as acceleration forces act upon the sensor.The capacitance between the plates changes if they move in relation to each other. Thus the acceleration is defined based on these variation in capacitance. Most accelerometers have a selectable range of forces to measure which ranges from ±1g up to ±250g. Typically, the smaller the range, the more sensitive the readings will be from the accelerometer. 

The MMA8452Q is a smart, low-power, three-axis micromachined accelerometer. This is packed with embedded functions with flexible user programmable options, configurable to two interrupt pins. The axes are defined as:

![A_2.png](https://bitbucket.org/repo/kMKX5xR/images/3796698465-A_2.png)



The connections needed are:


![A_3.png](https://bitbucket.org/repo/kMKX5xR/images/367837473-A_3.png)

MMA8452 provide 12-bit resolution in two's complement format. For every axis, data are stored in two register (MSB, LSB). The MMA8452Q has user selectable full scales of ±2g/±4g/±8g. Next table shows the values that should be writen in the configuration register for each case:


![A_4.png](https://bitbucket.org/repo/kMKX5xR/images/2919361197-A_4.png)

Next table shows the address related to the sensor and registers:


![A_5.png](https://bitbucket.org/repo/kMKX5xR/images/929924279-A_5.png)


Run the following code in IDE to show the digital acceleration for X, Y and Z axis:


```
#!python

import smbus
import time
# Get I2C bus
bus = smbus.SMBus(1)
# MMA8452Q address, 0x1C(28)
# Select Control register, 0x2A(42)
# 0x00(00)StandBy mode
bus.write_byte_data(0x1C, 0x2A, 0x00)
# MMA8452Q address, 0x1C(28)
# Select Control register, 0x2A(42)
#0x01(01)Active mode
bus.write_byte_data(0x1C, 0x2A, 0x01)
# MMA8452Q address, 0x1C(28)
# Select Configuration register, 0x0E(14)
# 0x00(00) Set range to +/- 2g
bus.write_byte_data(0x1C, 0x0E, 0x00)
time.sleep(0.5)
# MMA8452Q address, 0x1C(28)
# Read data back from 0x00(0), 7 bytes
# Status register, X-Axis MSB, X-Axis LSB, Y-Axis MSB, Y-Axis LSB, Z-Axis MSB, Z-Axis LSB
data = bus.read_i2c_block_data(0x1C, 0x00, 7)
# Convert the data, 2 bytes for each axis
xAccl = (data[1] * 256 + data[2]) / 16
if xAccl > 2047 :
# Maximum value for 12 bits is 4096
	xAccl -= 4096 
yAccl = (data[3] * 256 + data[4]) / 16
if yAccl > 2047 :
	yAccl -= 4096
zAccl = (data[5] * 256 + data[6]) / 16
if zAccl > 2047 :
	zAccl -= 4096
# Output data to screen
print ("Acceleration in X-Axis : %d" %xAccl)
print ("Acceleration in Y-Axis : %d" %yAccl)
print ("Acceleration in Z-Axis : %d" %zAccl)
```

# # Exercise 11: Working with accelerometer #
Modify previous code to work with a different full range and continuously (to return the axis orientation each second).


# Exercise 12: Working with accelerometer #
Write a code that turns off a LED if the accelerometer is facing down (maximized negative Z component) each second.


# Exercise 13: Working with accelerometer #
Write a code that turns off a LED if the accelerometer detects movement (each second).