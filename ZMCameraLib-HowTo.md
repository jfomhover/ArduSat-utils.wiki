### Purpose of the library

The ZMCameraLib is letting you interact with a serial jpeg camera from an Arduino. You can use this library with cameras of the "ZM" family (I noticed several of these cameras had the same protocol). The sketches in the library let you :
* say "hello" to the camera to check communication
* change the default baudrate
* change the camera ID
* ask for a snapshot and download the jpeg image for storing it to a SD file

### Limits you should know before considering using serial jpeg cameras with Arduino

Before considering buying a serial jpeg camera for an arduino-based project, you need to know a few issues and limits related to this kind of hardware.

* **memory limit preventing image processing** : a classical Arduino Uno (ATmega328) has a memory limit of 2Kb. Considering this limit, it is practically impossible to take a snapshot from a camera and manipulate the resulting image from your arduino code. Also, I haven't found any code for decompressing JPEGs in arduino memory. So even if you use a Mega it would be extremely difficult (impossible?) to access the pixel values of a snapshot to try to detect events (like someone passing by, or detect a shape). In practice, all you'll be able to do is to ask for a snapshot, and transfer the corresponding JPEG data to a SD card for further processing on your computer.

* **wiring : TTL or RS232, not both**. Some of the cameras you find on hardware suppliers are sold as "RS232/TTL selectable" as in _"you can choose which one you like on the fly"_, but in reality this selection is build-in and set up in factory. So, either you have an RS232 camera, or you have a TTL camera, and it's not both (maybe there are some, but I don't know yet). The thing is, on Arduino (UNO, Mega, Leonardo) you will have a "serial port" (hardware or simulated by software) that is relying on TTL. If you have a RS232 camera you will have to use an intermediary piece of hardware such as a [RS232-TTL converter](https://www.sparkfun.com/products/449) (can be found in any good hardware supplier ^^).

* **communication baudrate configured to 115200** : most of the serial jpeg cameras have a preconfigured default baudrate of 115200 bauds. When using an Arduino MEGA, this will not be an issue since the Mega has 4 hardware serial ports that can get to 115200 bauds with no problem. But when you use an Arduino UNO, you have only 1 hardware port, and usually you use this for Serial.print many things, like debug/verbose lines. When considering the wiring to the camera, your natural first move would be to connect it to some pins on the ArduinoUNO and use the [SoftwareSerial library](http://arduino.cc/en/Reference/SoftwareSerial). On Arduino UNO, this library can't handle baudrates above 38400 bauds, so you won't even be able to establish a first contact with the camera in order to change the defaut baudate (to set it to 9600 for instance).

In practice, except if your serial camera has built-in functionalities such as motion sensing, or if you want to train your students to the wonderfull issues of very small embedded systems, maybe it would be better to consider plugging other kind of sensors on your arduino, OR to connect your camera to another platform such as Raspberry PI.

### Cameras working with the ZMCameraLib:

The ZMCameraLib has been initially developped with the [0.3M pixel serial JPEG camera module from DFRobot](http://www.dfrobot.com/wiki/index.php/0.3M_pixel_serial_JPEG_camera_module_%EF%BC%88SKU%EF%BC%9ASEN0099%EF%BC%89). The [datasheet of this camera](http://www.dfrobot.com/image/data/SEN0099/camera%20module.pdf) relies on a protocol that seems to be common with other cameras such as the [C439 Serial Jpeg Camera Module](http://www.si-cube.com/Products/cctvequipment/24/) embedded into ArduSat-1 and ArduSat-X.

The library should theoretically work with the C439 because the datasheet/protocol used is exactly the same, as described in the specifications of the C439. But **it hasn't been tested yet with a real C439**.

Here is a list of possible cameras, the their status regarding testing with the ZMCameraLib :
* DFRobot's [0.3M pixel serial JPEG camera module](http://www.dfrobot.com/wiki/index.php/0.3M_pixel_serial_JPEG_camera_module_%EF%BC%88SKU%EF%BC%9ASEN0099%EF%BC%89) : working !
* SI-CUBE's [C439 Serial Jpeg Camera Module](http://www.si-cube.com/Products/cctvequipment/24/) : working !
* Adafruit's [TTL Serial JPEG Camera with NTSC Video](http://www.adafruit.com/products/397#Downloads) : seems to rely on a different protocol

### Determining your camera configuration (RS232/TTL and default baudrate)

Sometimes, even if the specifications displayed online seem complete, the only moment when you'll KNOW if your camera is based on RS232 or TTL is by looking at the antistatic package it is wrapped in on the day of delivery. As observed in two examples below (and can maybe be extended to other suppliers), the indication lies on a little sticker (see below) in which you'll find the voltage (V[...]), the default baudrate setup in factory (B[...]) or the protocol (C[...]).

![indications on communication protocol](https://github.com/jfomhover/ArduSat-utils/blob/master/docs/images/finding_rs232_ttl.png?raw=true)

### Status of the ArduSat Kit Camera ( SI-CUBE's C439 )

**Mar. 10, 2014** - The Camera responds to the HelloCamera sketch, the following way :

```
SEND[hex]:	5A 5A 5A 5A 5A 5A 5A 5A 5A 5A 5A 5A 5A 5A 5A 5A
SEND[hex]:	4D 4D 4D 4D 4D 4D 4D 4D 4D 4D 4D 4D 4D 4D 4D 4D
SEND[hex]:	
SEND[asc]:	ZZZZZZZZZZZZZZZZMMMMMMMMMMMMMMMM
SEND[hex]:	5A 4D 03 5A 23 
SEND[asc]:	ZM Z#
CAM[hex]:	5A 4D 31 33 30 56 36 2E 30 2E 34 2C 70 72 6F 5F 
CAM[hex]:	31 2C 73 65 6E 5F 30 5F 30 
CAM[asc]:	ZM130V6.0.4,pro_1,sen_0_0
```

But to execute other kind of commands, you HAVE TO specify the correct ID of the camera (0x00 by default ?), or the command will fail.

*** Wiring

(in construction)