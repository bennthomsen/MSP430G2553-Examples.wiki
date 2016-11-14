The **Events** code illustrates how to deal with synchronous and asynchronous events. In particular it illustrates how to use interrupts to capture a user pressing a switch and how tho use the millisecond timer to trigger regular events.

An edge interrupt is used to capture the falling and rising edge signal when a switch is pressed. In order to use interrupts the interrupt must first be added to the input pin that you want to observe in Energia this is done using the command below.

``` cpp
attachInterrupt(S2, falling, FALLING);  // Attach Interrupt to detect falling edge on S2
```
The code counts the number of edges (Bounces) that are observed when the switch is pressed and sends this data back
over the serial port. If switch bounce is not properly dealt with this will result in unexpected operation. e.g. if
the switch is used to increment a counter then multiple increments may occur with what the user thought was a single
switch press.

The code uses the millisecond timer to determine when the switch input has stopped bouncing by waiting for a time, set
by the DEBOUNCE_TIME parameter, after the last edge detect interrupt occurs before setting the pressed flag.
The DEBOUNCE_TIME should be adjusted to give the best trade off between rejecting the switch bounce and reponsivity
from a user perspective.

The red LED is used to indicate when the switch is pressed (LED on) and released (LED off).
A simple state machine is implemented to show the effect of pressing the switch. On each switch press the state machine should advance in a circular manner through the four states indicated by the Green LED Green: OFF, ON, SLOW FLASH, FAST FLASH

The flash operation also shows how you can efficiently carry out actions at regular intervals.