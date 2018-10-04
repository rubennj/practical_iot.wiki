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

# Exercise 3: Working with Pi Camera #

Now, you should modify previous code to change the contrast of the image to a value of 40 and the brightness to a value of 60. Moreover you should try some effects available for the image acquisition:

 ![7.png](https://bitbucket.org/repo/kMKX5xR/images/963318847-7.png)

You can use the following instructions:

```
#!python

camera.brightness= Value
camera.image_effect = Effect 
```



# Exercise 4: Pi Camera and Cloudinary #
To send our images to the cloud we are going to use Cloudianry. Cloudinary is a storage service specialized on images. They provide a python library to easily manage their services. Fist we should install it:
sudo pip3 install cloudinary
Second, we need to go to the Cloudinary web (http://cloudinary.com/) to register and get your api key and api secret.
 ![8.png](https://bitbucket.org/repo/kMKX5xR/images/3624860034-8.png)
The following example sends an image called foo.jpg to the cloud. 
Remember to use your personal api key and secret. 

```
#!python

import cloudinary
import cloudinary.api
from cloudinary.uploader import upload
cloudinary.config( 
  cloud_name = “Name”, 
  api_key = “Value”, 
  api_secret = “Value” 
)
upload("foo.jpg")
```


If we execute this code we can check the results on the following link  
https://cloudinary.com/console/media_library . 

Now you should join the camera read code with the cloud storage code to take a picture with the camera and send it to the cloud. 

# Raspberry Serial Protocol #

The 40-pin header provides access 3 different hardware serial ports:
•	UART
•	I2C
•	SPI

UART is a computer hardware device for asynchronous serial communication in which the data format and transmission speeds are configurable. The electric signaling levels and methods are handled by a driver circuit external to the UART. A UART is usually an individual (or part of an) integrated circuit (IC) used for serial communications over a computer or peripheral device serial port.
UART are formed by 3 fundamental lines: TX, RX y GND connected as follows. A particular characteristic of UART is that it uses TTL (transistor-transistor logic) which makes easier the communication of different devices without adapting voltages levels.
 
I2C is a serial protocol that uses only 2 bidirectional lines (SDA for data and SCL for clock). It was invented by Philips but other manufacturers have created compatible buses under other designations. It is widely used for attaching lower-speed peripheral to processors and microcontrollers in short-distance, intra-board communication. For example, a possible schematic could be one master (a microcontroller) and three slave nodes (an ADC, a DAC, and a microcontroller) with pull-up resistors Rp.
 
The design is a bus with a clock (SCL) and data (SDA) lines with 7-bit addressing. The bus has two roles for nodes: master and slave: 
-	Master node – node that generates the clock and initiates communication with slaves.
-	Slave node – node that receives the clock and responds when addressed by the master.
SPI was created by Motorola in the late eighties and one of its notable uses is the interface with SD memory cards. SPI devices communicate in full duplex mode using a master-slave architecture with a single master. The master device originates the frame for reading and writing. Multiple slave devices are supported through selection with individual slave select (SS) lines. The SPI bus specifies four logic signals: 
-	SCLK: Serial Clock (output from master)
-	MOSI: data output from master
-	MISO: data output from slave
-	SS: Slave Select (often active low, output from master)
Two possible SPI configurations are showed in the figures, (left) typical SPI configuration (master and three independent slaves) and (right) daisy chain configuration (master and cooperatives states).
 
# OLED monochrome screen #

We are going to use a small OLED monochrome screen that connects through an SPI bus.

 ![OLED.jpg](https://bitbucket.org/repo/kMKX5xR/images/2099132434-OLED.jpg)

To use the SPI port we must enable in the Raspberry Pi configuration program in the same way that we have previously done it for the camera.

 ![OLED_2.png](https://bitbucket.org/repo/kMKX5xR/images/4167983320-OLED_2.png)

To connect our display to the raspberry we use the connections shown on the figure. Red wire is 3.3 V and black is ground. The other ones are data connected to de MOSI pin, clock connected to the SPI clock and chips select and reset connected to general purpose pins. 

 ![OLED 3.png](https://bitbucket.org/repo/kMKX5xR/images/3838161079-OLED%203.png)

 ![OLED 4.png](https://bitbucket.org/repo/kMKX5xR/images/318001949-OLED%204.png)

We are going to use a driver from Adafruit to interact with our display. We download it from github using git clone. If we have not installed it previously we can install it with the apt-get command. Then we build and install the driver using the setup.py python script. 

```
#!python

sudo apt-get install git
git clone https://github.com/adafruit/Adafruit_Python_SSD1306.git
cd Adafruit_Python_SSD1306
sudo python setup.py install
```


To use the driver we have to configure serveral parameters; The SPI and dc and reset pins, the size of the display, and then we initialize the library. We use the Python image library to create a binary image with the same resolution as the OLED screen. We write on the image using this library. Finally we write the image on the display memory and refresh the display. 

```
#!python

import time
import Adafruit_GPIO.SPI as SPI
import Adafruit_SSD1306
from PIL import Image
from PIL import ImageDraw
from PIL import ImageFont

# Raspberry Pi pin configuration:
RST = 6
DC = 5
SPI_PORT = 0
SPI_DEVICE = 0
# 128x64 display with hardware SPI:
disp = Adafruit_SSD1306.SSD1306_128_64(rst=RST, dc=DC, spi=SPI.SpiDev(SPI_PORT, SPI_DEVICE, max_speed_hz=8000000))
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
draw.rectangle((0,0,width,height), outline=0, fill=0)
# Load default font.
font = ImageFont.load_default()
# Write two lines of text.
draw.text((20, 10),    'Hello',  font=font, fill=255)
draw.text((20, 30), 'World!', font=font, fill=255)

# Display image.
disp.image(image)
disp.display()

```

Now you should modify the code show a different image, for example, the reading of LDR seen in exercise 2.