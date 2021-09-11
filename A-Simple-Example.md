# Classic Flashing Light

So let’s get started with the classic blinking LED demo, but KAOS style…

## EEPROM Data Content 

The zeroth block of EEPROM data is reserved for the system, so we will start our hardware description at block. Using the serial monitor (described elsewhere) populate block 1 as follows:

The first four bytes are treated as printable ASCII characters and are used as the “tag”, or name for this device. You don’t have to use a tag, they are primarily to allow simpler remote control commands over the serial monitor, but they do help to keep track of things when viewing the EEPROM data.

The rest of the bytes are treated as binary, numeric data, all of which have special “magic number” meanings.

Byte 8 is used the same way in every case and tells us what type of data block we are, in this case the value 1 means DEVICE_DIGITAL_OUTPUT (from the file memory_map.h).

A digital output device needs to have an output pin, and this is provided in byte 4, in this case we just use the built in LED on pin 13. Note that pin numbers have their own special format [[described here|pin-numbers]].

We also need to know how often to update this device, which is given in byte 7. This is a TTR value, using a special format described here (TBD), but in this case represents an update every 100ms.

