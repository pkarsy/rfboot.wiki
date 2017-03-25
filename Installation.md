
In order to use rfboot succesfully there are quite a few steps initially but after that
the process is simple

# Software/PC side

First of all a linux PC is needed, for the development. I don't use Windows neither MAC
and is very hard for me to support another platform. You can use VirtualBox if
you really need to use rfboot from windows. Or mabe someone will do the porting (seems hard).

# usb2rf module

To build the usb2rf module you need an FTDI module a ProMini 3.3V and a CC1101 module and some jumper wires.
More information on this in rfboot/usb2rf folder. There, you can also find information on building a more
robust module on a custom PCB.


# Target (your electronics project)

### atmega328 MCU
This  includes a bare atmega328 with some caps etc. It also includes
many arduinos and clones. A very well suited arduino is the ProMini 3.3V. It has 3.3 regulator and can directly drive the CC1101 without level converters. It can powered directly from a Lithium cell, making it ideal for prototyping
Very Importand: You need an ISP programmer (usbasp, usbtiny etc) to burn the bootloader. After that no wires are required.

### CC1101 RF module
In order to communicate with the PC and upload code to MCU, the usb2rf module must be attached to the PC.

### Any other components your particular project needs.
This includes serial devices such as GSM modems, GPS modules witch can be attached to the hardware serial port, because rfboot does not use it.

