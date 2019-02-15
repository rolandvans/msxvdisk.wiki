Welcome to the msxvdisk wiki!

This hosts the code for the virtual MSX disk project.

The idea is to create a virtual disk drive for the MSX, by diverting all disk calls to a small driver (msxdisk.asm).
This driver translates all sector r/w commands and sends them via the joystick port to an Arduino.
The Arduino requests the data from the PC/Laptop that is connected to the Arduino via a 'high speed' 1Mbps connection.
Here a small Python program reads/writes sectors to a disk image.

Currently, it only works for a specific type of MSX, the NMS8245; but that should change.

Plenty of work to do:
-add TAPE output to Arduino so the driver software can be loaded with a tape load command bload"cas:"
-add SD card to make it a stand-alone solution
-display to show current status and selected disk/file/image
-