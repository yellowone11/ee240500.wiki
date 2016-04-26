# Topic
1. Linux device driver
2. GPIO and I2C

# Introduce Linux device driver and GPIO and I2C

## Introduction

1. Linux device driver

    A device driver is a computer program that operates or controls a particular type of device that is attached to a computer. A driver provides a software interface to hardware devices, enabling operating systems and other computer programs to access hardware functions without needing to know precise details of the hardware being used.
  Device drivers simplify programming by acting as translator between a hardware device and the applications or operating systems that use it. Programmers can write the higher-level application code independently of whatever specific hardware the end-user is using.

    For example, a high-level application for interacting with a serial port may simply have two functions for "send data" and "receive data". At a lower level, a device driver implementing these functions would communicate to the particular serial port controller installed on a user's computer. The commands needed to control a 16550 UART are much different from the commands needed to control an FTDI serial port converter, but each hardware-specific device driver abstracts these details into the same (or similar) software interface.

2. GPIO and I2C
   GPIO is general purpose I/O and is very basic. A GPIO pin can be toggled under the control of a microcontroller in any fashion you wish to program. I2C, SPI, and UART are all serial interfaces. A UART describes the peripheral interface for a standard PC serial interface that goes back to the 1970's. You remember 300 baud RS232 interface. A UART is good to 115kbaud. The advantage of a UART is that the PC serial interface has been around for a long time. 

  The I2C interface was developed by Phillips (now NXP) to communicate between a microcontroller and peripheral on chip. It originally was faster than a serial port, around 400kb/s. Recent versions can go as high as 4Mb/s. It is a two wire half duplex bus, so it isn't as fast as a SPI bus.

## The related parts of our lab
  In our lab, we can learn the structure of Linux device drivers. We also learn GPIO and I2C on an embedded system.
## question about our lab
 對 GPIO 以及 I2C 得具體功能還理解的不是很清楚 


  