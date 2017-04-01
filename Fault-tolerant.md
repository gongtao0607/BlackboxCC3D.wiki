A watchdog is set in the processor. It times out every 20ms, and is feed by PWM output.

The watchdog will reset the processor, if:
** No PWM sends out during 20ms **

If no PWM is detected in the input, there will be no output, thus the watchdog will trigger and keep resetting the processor (until PWM input is connected)