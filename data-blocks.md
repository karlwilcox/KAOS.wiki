# Data Blocks

An important concept to understand is the use of data-blocks. These are fixed size areas of memory used to describe and operate [devices], [[signal generators|signal-generators]] and [connectors].

A data block consists of 16 bytes of data, 10 of which are stored in the EEPROM, 6 bytes in RAM. Given the highly restricted size of both EERPOM and RAM there is unfortunately a  great deal of use of "magic numbers" within data blocks. Sorry about that, but there is a tradeoff between usage of these scarce resources and being able to support a large number of devices - for example an Arduino Nano has 1K of EEPROM and 2K of RAM, so 100 data blocks will consume all of the EEPROM and 30% of the RAM. This is fine, as we do not use the EEPROM for any other purpose and there is sufficient remaining space in RAM for program variables, stack etc. (We try to avoid much use of the heap in our code).

## EEPROM Data Block Layout

Some of the data block locations have a common meaning across all devices, signal generators and connectors, others are available to hold parameters which can be used to modify the behaviour of that item. We sometimes give different names to the same location - this may appear confusing but is intended to indicate how this particular location is being used. The EEPROM data block layout is shown below, the most common usage is given first:

| Block Offset | Name | Meaning |
|--------------|------|---------|
| 0 | EEPROM_TAG | printable name |
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | EEPROM_PIN1 | H/W pinout |
|   | EEPROM_PARAM0 | parameter 0 |
| 5 | EEPROM_PARAM1 | parameter 1 |
|   | EEPROM_PIN2 | 2nd h/w pin |
| 6 | EEPROM_PARAM2 | parameter 2 |
|   | EEPROM_PIN3 | 3rd h/w pin |
| 7 | EEPROM_TTR | default update timer |
|   | EEPROM_PARAM3 | parameter 3 |
|   | EEPROM_PIN4 | 4th h/w pin |
| 8 | EEPROM_BLOCK_TYPE | device type etc. |
| 9 | EEPROM_SOURCE | where to get output value |
|   | EEPROM_VALUE | default value |
|   | EEPROM_PARAM4 | parameter 4 |

For further information on the format of timers see [[timer values|timers]].

Apart from the TAG locations, and location 8, the block type, which are used the same way in all blocks, each type of block will typically use the other values in fixed ways:

### Output devices (LEDs, motors etc.)

Typically these will use the locations as follows:

* 4 - EEPROM_PIN1 - the pin the device is connected to
* 5 - EEPROM_PARAM1 - how the device should use the value provided by the source
* 6 - EEPROM_PARAM2 - (as above)
* 7 - EEPROM_TTR - the time between updates of this device
* 9 - (not used)

### Signal Generators

Typically these will use the locations as follows:

* 4 - EEPROM_PARAM0 - type of signal generator (flicker, wave etc.)
* 5 - EEPROM_PARAM1 - parameter values (wave length etc.)
* 6 - EEPROM_PARAM2 - as above
* 7 - EEPROM_TTR - time between updates for this signal
* 9 - EEPROM_PARAM4 - (sometimes) additional parameter or starting value

### Connectors

Connectors combine the output of 2 other sources using various operations (and / or, sum, max/min) and the locations are used as follows:

* 4 - EEPROM_PARAM0 - type of operation
* 5 - EEPROM_PARAM1 - address of data block for the first output
* 6 - EEPROM_PARAM2 - address of data block for the second output
* 7 - EEPROM_TTR - time between updates for this connector
* 9 - EEPROM_PARAM4 - initial value for this output

## RAM Data Block Layout

Each data block also has 6 bytes of RAM to hold the current state of the device, generator or connector (during normal operation the EEPROM is *NEVER* changed), the code refers to this as the STATE block.

The State block usage is largely common between all items, and is as follows:

| Block Offset | Name | Meaning |
|--------------|------|---------|
| 0 | STATE_TTR | time left before next update |
| 1 | STATE_PARAM1 | counters etc. as required |
| 2 | STATE_PARAM2 | as above |
| 3 | STATE_RUNTIME | value to use for STATE_TTR after update |
|   | STATE_PARAM3 | or additional counter etc.
| 4 | STATE_SOURCE | intially copy of EEPROM source, but can be overwritten |
|   | STATE_PARAM4 | or an additional counter |
| 5 | STATE_VALUE | The current value of this device, generator or connector |







