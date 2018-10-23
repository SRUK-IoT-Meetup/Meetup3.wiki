# Taking First Steps

This is a rough guide to getting up and running with the [blinkt LED light strip](https://shop.pimoroni.com/products/blinkt). It is not meant to replace other resources online - but to compliment and guide.


## Identify Active Pins

The blinkt LED Light strip is designed to slot onto the 40 pin header on the raspberry pi 3 or pi 0. 
The diagram below shows what pins are active on the LED strip and how they relate to the pins on a Raspberry pi.

![IoT Main Image](/SRUK-IoT-Meetup/assets/blob/master/images/pinout-blinkt.png)
 
In essence the working pins on this board are pin 4, 6, 16 and 18 where:
*  pin 4 = 5vdc
*  pin 6 = ground
*  ping 16 = data
*  ping 18 = clock

You will notice that the pins are numbered from 1 to 40 starting from top left, then down to bottom right. There is also another numbering scheme (called BCM) which shows the logical number that is used to identify pins internally to the chip, in this case 'broadcom' pinouts.


In your working directory you can get all content we will be using by cloning from the Meetup2 repo.
One way is to create an SRUK IOT directory then clone the repo you want. So from the command line do:

```shell

   $ mkdir sruk-iot-meetup
   $ cd sruk-iot-meetup
   $ git clone https://github.com/SRUK-IoT-Meetup/Meetup2.git

```

## Learn About LED's

We will be using small low powered [LED lights](https://en.wikipedia.org/wiki/Light-emitting_diode).
They are low power light emitting diodes. Simple fact is that being a diode it conducts in one direction.
This means that if you supply from a power supply with low impedance you will get high current!!!

See if you can learn what side is +ve and what side is -ve with our Diode?


## Learn About GPIO

Each micro controller has a row of pins where you can connect to your bread board or directly with our
jumper cables. Your program will control each pin to perform a function. For example the mbed has [this pin configuration](https://os.mbed.com/users/fraserphillips/notebook/mbed-gpio-pin-table/). The pins are called
GPIO pins. General Purpose Input & Output.

Use Google to find out the pin configuration of the micro controller that you have.

## Color Codding Resistors

As mentioned previously, you will need to use a resistor to limit the current flow in your simple LED
light. Resistors have color bands to represent it's impedance measured in Ohms.
The chart shows how to measure the impedance of resistors. 

![resistor color chart](https://github.com/SRUK-IoT-Meetup/assets/blob/master/images/resistor_4_band_code.gif)


## Run a Program to Blink a Light

The hello world of micro controllers is to make a light blink on the board. Normally each board will have a
small light that you can control. The idea is to get a program onto your micro controller that can make the light
turn on. Thus proving the basics are working with your device.

### For Mbed Light Blinking

The embed uses an [oline compiler](https://account.mbed.com/). Once you have created an account on the mbed web site there should already be a hello world program. The program should look exactly like:

```code
#include "mbed.h"
 
DigitalOut myled(LED1);
 
int main() {
    while(1) {
        myled = 1;
        wait(0.2);
        myled = 0;
        wait(0.2);
    }
}
```
Use your GUI to compile the code in the cloud, then save the binary onto the mass storage device. The mbed
exposes a drive where you can copy files to as a USB mass storage device. Restart your board by pressing
the reset pins. You can go directly to an example [here](https://os.mbed.com/users/simon/code/HelloWorld/docs/03c191369089/main_8cpp_source.html)


### For Micropython Light Blinking

The pyboard looks different to other controllers it's show below:

![pyboard](https://github.com/SRUK-IoT-Meetup/assets/blob/master/photos/pyboard_usb_micro.jpg)

The Micropython board also exposes a USB mass storage device when plugged into your computer. This time
you will need to drag and drop ( or copy ) your python files onto the mass storage device and reset the device
to run the program. There are 3 basic steps to get your device up and running which are far better explained 
on the micropython web site which are:

1.   [Connecting ](http://docs.micropython.org/en/v1.9.3/pyboard/pyboard/tutorial/script.html) the pyboard and interfacing to it and it's file system
2.   [Getting the python interpreter prompt](http://docs.micropython.org/en/v1.9.3/pyboard/pyboard/tutorial/repl.html) (REPL) over your USB connection.
3.   [Turning on](http://docs.micropython.org/en/v1.9.3/pyboard/pyboard/tutorial/leds.html) lights and basic concepts.

If this is too much work. You can simple copy this code to your main.py on your Micropython board which is
typically on Linux within directory /media/your-directory/PYBFLASH/ then press the reset button on your device.

```code

# main.py -- put your code here!
# This program will make the LED lights flash on your microcontroller
# board. This works with 1st and 2nd Generation boards.

led1 = pyb.LED(1)
led2 = pyb.LED(2)
led3 = pyb.LED(3)
while True:
    led1.toggle()
    pyb.delay(1000)
    led2.toggle()
    pyb.delay(1000)
    led3.toggle()
    pyb.delay(1000)

```


### For ARTIK Light Blinking

The ARTIK board by our very own Samsung is similar in many ways to other micro controllers in look. It is mounted
on a dev board to provide access to the module - which is quite small. The board we are using is running TizenRT
which is a cut down Linux like real time OS. The picture shows the position of on board test switches and LED 
lights.
The board looks like:

![artik board](https://github.com/SRUK-IoT-Meetup/assets/blob/master/photos/a053-board-reference-led-test.jpg)

To run this demo requires many steps which are fully documented on the Artik website. In this case it's better
to just link to the Artik documentation, which you can [find here](https://developer.artik.io/documentation/artik-05x/tutorials/blink-an-led.html)


### For Raspberry Pi Light Blinking

The Raspberry Pi is a full blown Linux computer. Hence there is no real equivalent for flashing a demo light.
The abundance of resource for this platform are far superior than what we could achieve here. And for that
fact we will simply point the user to the Raspberry Pi 'hello world' example to get up and running!
The Raspberry Pi [Hello World](https://projects.raspberrypi.org/en/projects/demo-programs)
