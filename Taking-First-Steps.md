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

You will notice that the pins are numbered from 1 to 40 starting from top left, then down to bottom right. There is also another numbering scheme (called BCM) which shows the logical number that is used to identify pins internally to the chip, in this case 'broadcom' pinouts. It's important to know that your program will probably refer to the BCM pin numbers, but they will physically (in most cases) map to a different pin number.

This information is on line [here](https://pinout.xyz/pinout/blinkt#) and better presented than what I can achieve!

In your working directory you can get all content we will be using by cloning from the Meetup3 repo.
One way is to create an SRUK IOT directory then clone the repo you want. So from the command line do:

```shell

   $ mkdir sruk-iot-meetup
   $ cd sruk-iot-meetup
   $ git clone https://github.com/SRUK-IoT-Meetup/Meetup3.git

```

## Connect Your Blinkt

We will be using small low powered blinkt light. They are high light output LED's. Each light can be set to an intensity from 0-10 and an RGB value from 0-255. There are 8 LED lights on each strip.

See if you can connect up the blinkt light to one of the microcontrollers?


## Run a Program to Blink a Light


### For Mbed Light Blinking

The embed uses an [oline compiler](https://account.mbed.com/). Once you have created an account on the mbed web site there should already be a hello world program. The program should look exactly like:
Use your GUI to compile the code in the cloud, then save the binary onto the mass storage device. The mbed
exposes a drive where you can copy files to as a USB mass storage device. Restart your board by pressing
the reset pins. You can go directly to an example [here](https://os.mbed.com/users/simon/code/HelloWorld/docs/03c191369089/main_8cpp_source.html)




### For Raspberry Pi Blinkt

The Raspberry Pi is a full blown Linux computer. Hence the simplest way to get your light working is to follow the official blinkt light [tutorial here](https://github.com/pimoroni/blinkt).

There is an example program called rgb.py which is part of the examples in the pimoroni github repo and copied for people who want to follow this demo from start to finish without context switching. This program will be in the python directory. From the code you can see:

``` code

#!/usr/bin/env python

import sys
import blinkt

def usage():
    print('Usage: {} <r> <g> <b>'.format(sys.argv[0]))
    sys.exit(1)

if len(sys.argv) != 4:
    usage()

# Exit if non integer value. int() will raise a ValueError
try:
    r, g, b = [int(x) for x in sys.argv[1:]]
except ValueError:
    usage()

# Exit if any of r, g, b are greater than 255
if max(r, g, b) > 255:
    usage()

print('Setting Blinkt to {r},{g},{b}'.format(r=r, g=g, b=b))

blinkt.set_clear_on_exit(False)
blinkt.set_all(r, g, b)
blinkt.show()


```
The program takes 3 integer values on the command line to set the RGB value of the light.
The blinkt library  has a set_all method which sets all pixels of the light taking the RGB values.

To run the program from your terminal do:

    /$  python rgb.py  255 255 255

This should set all pixels to white.
