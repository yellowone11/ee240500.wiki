# Lab2 Preview report
## Topic
* Introduce kermit and the meaning of U-boot and TFTP 


## Step
* install and start kermit for serial terminal
* install/update U-boot to Nitrogen6X
* setup TFTP Server and Setup U-boot internet configuration
* install kernel and rootfs to SD card
* login and configure network for Nitrogen6X

##Introduce kermit, a file-transfer and -management protocol
**Introduction**

  Kermit is a suite of computer programs for many types of computers that implements that protocol as well as other communication functions ranging from terminal emulation to automation of communications tasks through a high-level cross-platform scripting language. The software is transport-independent, operating over TCP/IP connections in traditional clear-text mode or secured by SSH, SSL/TLS, or Kerberos IV or V, as well as over serial-port connections, modems, and other communication methods.

  Before Kermit executes any other commands, it will execute the commands in its initialization file, .kermrc, in your home directory. This characteristic makes Kermit can be easily used to customize its behavior by using appropriate initialization commands.

**Related part to our lab**

  Because Kermit can be easily used to customize its behavior by using appropriate initialization commends, I think we it may be useful in follow-up labs.

## U-boot,the standard boot loader used in ARM boards
1. U-Boot is a typical free software project
2. Assuming that your board is already supported by U-Boot,
there should be one entry corresponding to your board in the
boards.cfg file.
3. Connect the target to the host through a serial console, Power-up the board. On the serial console, you will see
something like:
```
U-Boot 2013.04 (May 29 2013 - 10:30:21)
OMAP36XX/37XX-GP ES1.2, CPU-OPP2, L3-165MHz, Max CPU Clock 1 Ghz
IGEPv2 + LPDDR/NAND
I2C: ready
DRAM: 512 MiB
NAND: 512 MiB
MMC: OMAP SD/MMC: 0
Die ID #255000029ff800000168580212029011
Net: smc911x-0
U-Boot #
```
**Compiling U-boot**
* U-Boot must be configured before being compiled -- make _BOARDNAME_defconfig_
* Make sure that the cross-compiler is available in PATH --  if your cross-compiler executable is _arm-linux-gcc_:
make _CROSS_COMPILE=arm-linux-_
* The main result is a _u-boot.bin_ file, which is the U-Boot
image

## TFTP, Trivial File Transfer Protocol
1. Network transfer from the development workstation to U-Boot
on the target takes place through TFTP
2. Somewhat similar to FTP, but without authentication and over
UDP

  
  