As software outside of this repository is evolving rapidly, some of these comparisons may be outdated when you are reading this.

# differences with optiboot / atmegaboot

### size
The size of rfboot is about 3.5Kbytes witch means that eats 4Kb bootloader space. This is certainly big, especially
compared to optiboot(512 bytes). However what is important is the **free** space that can be used for application code.

- optiboot : 32-0.5 = 31.5 Kbytes

- atmegaboot (proMini) : 32-2 = 30 Kbytes

- rfboot : 32-4 = 28 Kbytes, wich is not as good as 31.5Kbytes but it is OK. If a project really needs more than 28Kb, then it probably needs another MCU anyway.

### MCU interface
optiboot/atmegaboot uses Serial connection, while rfboot uses SPI to communicate with the CC1101 chip. This can be a plus or minus, if other components of your project compete for these recourses.

### friendliness
Certainly a user should be familiar with basic concepts of MCU before try to use a different bootloader than
the stock one witch is coming with ProMini for example. 

#differences with other bootloaders

