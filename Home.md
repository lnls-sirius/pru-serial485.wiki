### Introduction
PRUserial485 is a high-performance UART interface, designed to run on some Beagleboard single board computers (especially on Beaglebone Black/Green), based on MAX3107 UART chip. Working as a half-duplex interface, it reaches data transfer up to 12 Mbps and its core is the Programmable Real-Time Unit (PRU) embedded on Sitara AM335X processor.


### Motivation
This interface has been implemented to be a connection point between Sirius Controls System and several equipment (commercial or in-house developed ones) from many subsystems, which can be remotely controlled via serial interface (preferable RS-485 standard).

Focused on interacting with Sirius Power Supply Controllers (called UDCs), a high baud rate is required, once their control and monitoring are essential for accelerators to work properly. The higher it is, the more information about them is available to PS team, physicists and operators.

Using Beaglebone's PRUs allow us to have real-time operations inside a Linux userspace, thus increasing system performance and maintenance, as well as decreasing further code development complexity.



### Hardware Design
Once it is a software project based on Beaglebone Black, a baseboard is needed in order to place external hardware components and physically connect equipment to be monitored. For this purpose, SERIALxxCON, a multi-serial hardware interface, was designed to provide level converters and many other features.
For further information, see [project details](https://wiki-sirius.lnls.br/mediawiki/index.php/CON:SERIALxxCON).


### Software Developments
This is what this project consists on. The code development for pru-serial485 can be divided into three main blocks:

- Hardware access coding for Programmable Real-Time Unit (ASM coding)
- Low level library for userspace (C library)
- High level library (Python module built from C library)