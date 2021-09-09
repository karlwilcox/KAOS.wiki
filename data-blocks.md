# Data Blocks

An important concept to understand is the use of data-blocks. These are fixed size areas of memory used to describe and operate [devices], [[signal generators|signal-generators]] and [connectors].

A data block consists of 16 bytes of data, 10 of which are stored in the EEPROM, 6 bytes in RAM. Given the highly restricted size of both EERPOM and RAM there is unfortunately a  great deal of use of "magic numbers" within data blocks. Sorry about that, but there is a tradeoff between usage of these scarce resources and being able to support a large number of devices - for example an Arduino Nano has 1K of EEPROM and 2K of RAM, so 100 data blocks will consume all of the EEPROM and 30% of the RAM. This is fine, as we do not use the EEPROM for any other purpose and there is sufficient remaining space in RAM for program variables, stack etc. (We try to avoid much use of the heap in our code).

Some of the data block locations have a common meaning across all devices, signal generators and connectors, others are available to hold parameters which can be used to modify the behaviour of that item. We sometimes give different names to the same location - this may appear confusing but is intended to indicate how this particular location is being used. The EEPROM data block layout is shown below, the most common usage is given first:

| Block Offset | Name | Meaning |
|--------------|------|---------|
| 0 | EEPROM_TAG | printable name |
| 1 | | |
| 2 | | |
| 3 | | |
|--------------|------|---------|
| 4 | EEPROM_PIN1 | H/W pinout |
|   | EEPROM_PARAM0 | parameter 0 |
|--------------|------|---------|
| 5 | EEPROM_PARAM1 | parameter 1 |
|   | EEPROM_PIN2 | 2nd h/w pin |
|--------------|------|---------|
| 6 | EEPROM_PARAM2 | parameter 2 |
|   | EEPROM_PIN3 | 3rd h/w pin |
|--------------|------|---------|
| 7 | EEPROM_TTR | default timer |
|   | EEPROM_PARAM3 | parameter 3 |
|   | EEPROM_PIN4 | 4th h/w pin |
|--------------|------|---------|
| 8 | EEPROM_BLOCK_TYPE | device type etc. |
|--------------|------|---------|
| 9 | EEPROM_SOURCE | where to get output value |
|   | EEPROM_VALUE | default value |
|   | EEPROM_PARAM4 | parameter 4 |
|--------------|------|---------|

