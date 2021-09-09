# Storing Time Values

Typically when we think about timings in Arduinos for light control etc. we think about the unsigned long values returned by the millis() function. Whilst this is very accurate it takes up 4 bytes of RAM - it is also spuriously precise in many instances: do we really need to time something over 4950 milliseconds, or is it sufficient to just use 5s? Similarly, is there value in timing something to happen every 5 minutes and 5 seconds, or is it sufficient to use 5 minutes instead? Will those watching our blinky lights actually be aware of these differences?

To take advantage of this unnecessary level of precision we can encode time values into two parts, and combine those into a single byte.

The first 2 bits of the byte we will use to encode the time period that we are intersted in. Arbitrarily I have chosen the following bit mappings and periods:

* 00 - 20 milliseconds
* 01 - 100 milliseconds
* 10 - 1 second
* 11 - 10 seconds

The remaining 6 bits we will use as a multiplier for that period, allowing us to describe lengths of time up to 63 times longer than our basic periods here.

Hence we can describe the following ranges of time:

| smallest value | largest value | resolution |
|-------------|------|------------|
| 20ms | 1.26s | 20ms |
| 100ms | 6.3s | 100ms |
| 1s | 63s (1 min) | 1s |
| 10s | 620s (10.33 mins) | 10s |

Hence, using a single byte we can describe a range of times from 20ms to ten minutes! This should be plenty for the purposes of pretty light linking (and for longer intervals we can use time of day values)

The sharp eyed will notice a couple of points - we don't seem to have used value 0b11111111 (which would be 630 seconds) are there are 4 redundant values 0b00000000, 0b01000000, 0b10000000, and 0b11000000, all of which appear to mean "zero" or no time.

We have decided to give special meanings to all of these:

0b11111111 or 255 means NO TIMER RUNNING - this is convenient as it happens to be the default value of EEPROM that hasn't been written to so is a "safe" choice for the do-nothing option.

The 4 appararently redundant values we define as having the special meaning CHOOSE A RANDOM (non-zero) VALUE for the remaining bits. This 0b00000000 will actually give us a random time between 10ms and 1260ms. Similarly 0b01000000 will give us a random time period between 100ms and 6.3s. We are just making use of otherwise wasted values here, if you want more control over upper and lower timer values you can scale the output value from a random analog signal generator.

Finally, we should also note that there is a certain degree of overlap between these ranges, especially at the lower end. Indeed, a time of 1 second can be encoded as any of 50 * 10ms, 10 * 100ms or 1 * 1s. Whilst it might seem to make sense to put the ranges "end-to-end" I feel this gives unncessary "jumps" in the granularity. We *do* need a wider range of times around the 1 second mark - flickering candles need to flicker on the order of tens of milliseconds, car indicators need to flash around once per second. We have plenty of scope here to get almost exactly the value we need at these shorter intervals. If you disagree, the ranges are easily changed by modifying the #define statements in the code.

 