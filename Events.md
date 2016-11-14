The **Events** code illustrates how to deal with synchronous and asynchronous events. In particular it illustrates how to use interrupts to capture a user pressing a switch and how tho use the millisecond timer to trigger regular events.

An edge interrupt is used to capture the falling or rising edge signal when a switch is pressed. In order to use interrupts the interrupt must first be added to the input pin that you want to observe in Energia this is done using the command below.

``` cpp
attachInterrupt(S2, falling, FALLING);  // Attach Interrupt to detect falling edge on S2
```
This will cause the interrupt function **falling()** to be called whenever a **FALLING** edge is detected on the pin that switch **S2** is connected to. The **falling()** function must be defined in your code e.g.

``` cpp
void falling() {
  fall_count++;
  last_time = millis();
}
```
The falling() interrupt function counts the number of edges (Bounces) that are observed when the switch is pressed. If switch bounce is not properly dealt with this will result in unexpected operation. e.g. if the switch is used to increment a counter then multiple increments may occur with what the user thought was a single switch press. In order to ensure that the switch has finished bouncing the interrupt function also records the time at which the edge was detected using the millisecond counter value. In the main loop the switch is only recorded as pressed if at least one falling edge has been detected and if the interval between the current time (millis()) and the last time (last_time) and edge was detected is greater than the DEBOUNCE_TIME.
``` cpp
 if (fall_count && ((millis() - last_time) > DEBOUNCE_TIME)) {
    fall_count = 0;                         // Reset falling edge count
    pressed = true;                         // set flag to indicate that switch is pressed
    attachInterrupt(S2, rising, RISING);    // Attach rising edge Interrupt to detect release of switch
  }
```
When a press event is successfully detected the fall_count is reset and the press flag is set to true, the pin Interrupt is also changed to the falling edge in order to detect the release of the pin.
The DEBOUNCE_TIME should be adjusted to give the best trade off between rejecting the switch bounce and reponsivity
from a user perspective.

The red LED is used to indicate when the switch is pressed (LED on) and released (LED off).
A simple state machine is implemented to show the effect of pressing the switch. On each switch press the state machine should advance in a circular manner through the four states indicated by the Green LED Green: OFF, ON, SLOW FLASH, FAST FLASH

The flash operation also shows how you can efficiently carry out actions at regular intervals.