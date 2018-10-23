# Welcome to the Meetup3 wiki!

![IoT Main Image](/SRUK-IoT-Meetup/assets/blob/master/images/iot-main.png)

This details what we will try and cover in our second Internet of Things meetup. It's WiKi, so open to everyone for updates and changes in the group.


## What We Will Do

This meetup is all about 1 wire bus protocols in micro controllers. We will look at the Blinkt LED light strip.
It uses 2 wires to control many LED lights.

The Wiki is all about why we need to use bus protocols on micro controllers. I'll not have time (or in depth knowledge) to go through the many bus protocols at can be used. But by picking a basic one that is used to control simple lights we can see why they are so important and why they are used - I believe this should be about learning and sharing - in the initial stages. For this month here is the proposal:


### Getting Setup

Get a Blinkt light strip, understand the configuration, wiring of the pin's and how it can connect to a device. We are targeting 3.
* Raspberry Pi
* mbed from ARM
* Micropython from Micropython

Get your kit setup on your desk. You should have a power supply, blinkt light, raspberry pi 3, zero, micropython, or mbed board. Find out [details here](https://github.com/SRUK-IoT-Meetup/Meetup3/wiki/Getting-Setup)


### Take First Steps

For this we will be looking at:
1.  Identify the active pins that your setup will use. There should be a +ve, -ve, clock pin and data pin.
2.  Run a program which will blink a light.
3.  Learn the basics of how the micro controller feeds data along a pin which gets latched and input via the clock pin.
4.  Learn about other protocols that are typically used on micro controllers such as SPI, and I2C (pronounced 'Eye squared C'.
5.  Understand why we do this.

Find out [more here](https://github.com/SRUK-IoT-Meetup/Meetup3/wiki/Taking-First-Steps)


## What We Will Cover

The main thing for this month is learning about hopefully using a library that implements a protocol for you which you will use to exploit the LED strip. There are a limited number of pin's that you can control on a microcontroller - so when you need to control many things using a bus protocol allows you to take advantage of using fewer pins to control many things. Go [here](https://github.com/SRUK-IoT-Meetup/Meetup2/wiki/What-We-Will-Cover) for more details.


## Micro Controllers

We are using 4 different types of micro controllers and miniature computers. 
* The [Raspberry Pi](https://www.raspberrypi.org/) version 3 and zero(W).
* The ARM [Mbed](https://account.mbed.com)
* [Micropython](https://micropython.org/) micro controller.

 

