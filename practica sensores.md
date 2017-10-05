Sensores

Light Sensor
```
#!python

from gpiozero import LightSensor,LED

ldr = LightSensor(18)

led = LED(4)
while True:
    print (ldr.value)
    if ldr.value > ldr.threshold :
        led.off()
        print("light")
    else :
        led.on()
        print("dark")

```

Camera

```
#!python

import cloudinary
import cloudinary.api
from cloudinary.uploader import upload
from time import sleep
from picamera import PiCamera

camera = PiCamera()
camera.resolution = (1024, 768)
camera.start_preview()
sleep(2)
camera.capture('foo.jpg')
camera.stop_preview()

cloudinary.config( 
  cloud_name = "jartieda", 
  api_key = "765453143841234", 
  api_secret = "40Vuxz9ENA62Ce29hkxBl7aaa" 
)
upload("foo.jpg")

```