# Classic Flashing Light

So let’s get started with the classic blinking LED demo, but KAOS style…

## EEPROM Data Content 



### The LED Hardware

The zeroth block of EEPROM data is reserved for the system, so we will start our hardware description at block 1. Using the serial monitor (described elsewhere) populate block 1 as follows:

| Actual Offset | Offset Name | Value | Value Name | Meaning |
|---------------|-------------|-------|------------|---------|
| 0 - 3 | EEPROM_OFFSET_TAG | "LED1" | n/a | Tag |
| 4 | EEPROM_PIN1 | 13 | n/a | h/w address of output pin |
| 5 | EEPROM_PARAM1 | 0 | COPY_VALUE | Operator on source value |
| 6 | (not used) | 255 | (EEPROM_DEFAULT) | |
| 7 | EEPROM_RUNTIME | 65 | TTR_100ms | update rate for this device |
| 8 | EEPROM_BLOCK_TYPE | 1 | DEVICE_DIGITAL_OUTPUT | type of block (a device) |
| 9 | EEPROM_SOURCE | 2 | (block number) | Location of source value |

The first four bytes are treated as printable ASCII characters and are used as the “tag”, or name for this device. You don’t have to use a tag, they are primarily to allow simpler remote control commands over the serial monitor, but they do help to keep track of things when viewing the EEPROM data.

The rest of the bytes are treated as binary, numeric data, all of which have special “magic number” meanings.

Byte 8 is used the same way in every case and tells us what type of data block we are, in this case the value 1 means DEVICE_DIGITAL_OUTPUT (from the file memory_map.h).

A digital output device needs to have an output pin, and this is provided in byte 4, in this case we just use the built in LED on pin 13. Note that pin numbers have their own special format [[described here|pin-numbers]].

We also need to know how often to update this device, which is given in byte 7. This is a TTR value, using a special format described here (TBD), but in this case represents an update every 100ms.

Most importantly of all, is this device on or off? The answer to this question is controlled by the 3 remaining bytes:

Byte 9 is the block number of a signal generator - we will be putting this into block 2, so we will put that value in for now.

Bytes 5 & 6 can be used in combination to apply a condition to the value returned by the signal generator. This is described in more detail below, but for the moment we can just leave the default values of 255 in both bytes - this will be taken to mean "copy the value of the signal generator to the value of the digital output", which is a sensible default action.

### The Signal Generator

Now we will turn our attention to block 2, which we will use to describe our signal generator. From the list of available signal generators we see that there is one called ACTION_FLASH, which sounds like just what we need. We will populate the bytes of the block as follows:

| Actual Offset | Offset Name | Value | Value Name | Meaning |
|---------------|-------------|-------|------------|---------|
| 0 - 3 | EEPROM_OFFSET_TAG | "FLSH" | n/a | Tag |
| 4 | EEPROM_PARAM0 | 69 | (none) | Time period the device is on (500ms) |
| 5 | EEPROM_PARAM1 | 69 | (none) | Time period the device is off (500ms) |
| 6 | (not used) | 255 | (EEPROM_DEFAULT) | |
| 7 | (not used) | 255 | (EEPROM_DEFAULT) | |
| 8 | EEPROM_BLOCK_TYPE | 10 | ACTION_ON_OFF_TIMER | block type (sig-gen) |
| 9 | (not used) | 255 | (EEPROM_DEFAULT) | |

Bytes 0 to 3 are readable text used as the tag, so let's call this block FLSH to remind us that it is 0.5 second on / 0.5 second off flash.

As always, byte 8 is the data block type, so we will set its value to "ACTION_FLASH". Looking at the instructions for this signal generator we see that byte 4 is the time that the signal is "ON" (or 1) and byte 5 is the time that the signal is "OFF" (or 0). Since these are time values they are encoded using the TTR format {add link}, in this case we want both of them to be 0.5 seconds so we can use 0b01000101 or decimal 69 for both of them.

The other bytes are unused and can be left at their default values.

And that's it! We can press the reset button and watch our LED flash away!

Now that may seem a long winded way to implement something that could be done in 10 lines of code, but consider how simple it is now to expand or modify this - without changing or adding a single line of code!

# Adding to the Basics

Want to change the flash period? Change the EEPROM values in block 2, bytes 4 & 5. And don't forget the on / off periods do not have to be equal, we have complete control over them from 200ms(*) to 10 minutes for each independently!

(*) see discussion on relative update rates elsewhere

Want to add a second LED flashing at the same rate? Add a new block, 3 identical to block 1 but with a different tag name and a different pin value (e.g. 14) - attach an LED to this pin.

Want to make this second LED flash in the _opposite_ sense to the first? Set byte 4 of block 3 to NOT_EQUAL (magic number 7) and byte 5 to 1. Now this second LED will light up when the output of the ACTION_ON_OFF_TIMER signal generator is not(1), i.e. when it is OFF, and hence we have alternate flashing LEDs!

For completeness, the EEPROM data for the final stage is shown below.

| Block no. | (0-3) |  4 | 5  |  6 | 7  |  8 | 9  | Notes |
|-----------|-------|----|----|----|----|----|----|-------|
| 0         | n/a   |    |    |    |    |    |    | Reserved for system |
| 1         | LED1  | 13 | 0  |255 | 65 | 1  | 2  | LED flashing with block 2 value |
| 2         | FLS1  | 69 | 69 | 255 | 255 | 10 | 255 | 0.5s on/off signal generator |
| 3         | LED2  | 14 | 7  | 1 | 65 | 1  | 2  | LED flashing opposite block 2 value |

Again, yes, we could have done all this in code, but we have accomplished these things without modifying a single line of code, just be changing values in the EEPROM, and there are many other effects that can be created with equal ease!
