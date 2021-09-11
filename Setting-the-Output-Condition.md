# Conditions for Hardware Outputs

We have seen how data blocks are used to describe hardware connections, and that we can also connect this hardware with the output of a signal generator. {link to simple example}. By default the output of the signal generator is copied directly to the output of the hardware, but we also have other options.

Within the data block for the hardware output device, bytes 4 and 5 can be used to set a condition or a transform between the signal generator and the hardware output. We saw one manifestation of this in the simple example, where the second LED was set to the opposite sense of the ACTION_FLASH signal generator.

When setting a condition, byte 4 is referred to as th operator, and byte 5 is the (sometimes optional) operand. The present list of operators is shown below, although there is plenty of space for expansion if required.

## COPY_VALUE

The signal generator output value is copies directly to the hardware output. (Note that on a digital output any non-zero value turns the output pin ON, so it is fine to connect a digital device to an analog signal generator. Conversely, we adopt the convention that the value "1" passed to a PWM output actually means "255", or fully on. This does mean that we can never use the actual PWM value of 1 but this is possibly insufficient to be noticed anyway, and you can always use "2" instead. What it does mean is that you can connect the output of a digital signal generator to a PWM hardware device and still get sensible results).

## LESS_THAN

This should be read as meaning "The operand is LESS_THAN" the signal generator value. This is a digital output, with values either 0 or 1. For use with PWM outputs you may find the VALUES_BELOW operator more useful.

## GREATER_THAN, GREATER_EQUAL, LESS_EQUAL

Corresponding logical operations with digital outputs. Note that VALUES_ABOVE may be more useful with PWM output devices.

## EQUAL_TO, NOT_EQUAL

A digital output comparisaon operation

## MOD_EQUAL, MOD_NOT_EQUAL

The calculation "value from signal generator modulus operand" is carried out and a digital output returned, based on whether the result is zero or not.

## MULTIPLY, DIVIDE

The signal generator value is multiplied or divided by the operand. Note that the multiplication MAY overflow, however the division operator IS protected against division by zero; 0 will be returned in this case. These operators are most useful for PWM outputs (they don't really make any difference to digital outputs).

## PLUS, MINUS

The operand will be added to, or subtracted from the signal generator value. Note that both overflow and underflow protection is provided, the values are constrained to 255 and zero. These are most useful for PWM outputs but can be used to produce similar effects to GREATER_THAN for digital outputs, although with much less clarity!

## VALUES_ABOVE

If the signal generator value is above the operand then the signal generator value is returned, otherwise 0. This can be used, for example, to select only the upper parts of a sine wave generator for a PWM output. For digital outputs it has the same effect as GREATER_THAN.

## VALUES_BELOW

As above, in the opposite sense.

## INVERSE

We subtract the signal generator value from 255 and return that. This can be used, for example, for inverting the output of a sine wave signal generator and is of most use to PWM outputs.

# Extending this functionality

Is very straight forward, add a new magin number in magic_numbers.h and add a new case to the function evaluate in actions.cpp.