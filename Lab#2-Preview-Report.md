# Lab2 Preview report
## Topic
* Introduce kermit, U-boot and the function of root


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

##Introduce U-boot
**Introduction**