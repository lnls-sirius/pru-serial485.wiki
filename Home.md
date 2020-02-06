### Introduction
PRUserial485 is a high-performance UART interface, designed to run on some Beagleboard single board computers (especially on Beaglebone Black/Green). Working as a half-duplex interface, it reaches data transfer up to 12 Mbps and its core is the Programmable Real-Time Unit (PRU) embedded on Sitara AM335X processor.


### Motivation
This interface has been implemented to be a connection point between Sirius Controls System and several equipment (commercial or in-house developed ones) from many subsystems, which can be remotely controlled via serial interface (preferable RS-485 standard).

Focused on interacting with Sirius Power Supply Controllers (called UDCs), a high baudrate is required, once their control and monitoring are essential for accelerators to work properly. The higher it is, the more information about them is available to PS team and operators.

Using Beaglebone's PRUs allow us to have real-time operations inside a Linux userspace, thus increasing system performance and maintenance, as well as decreasing further code development complexity.



### Hardware Design



### Software Developments