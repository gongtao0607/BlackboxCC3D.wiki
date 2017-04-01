Safety is the very first consideration during the development. Safety means the PWM signal always pass-though as fast as possible, and always reliable. The following strategies are used:
* The PWM/RPM pass-though functions are initialized at very first moment after power up.
* The PWM/RPM signal input has a highest preemption priority. (PWM signal preempt any other interrupt, and no interrupt can preempt PWM signal).
* During any possible processor fault, processor immediately resets.
* A watchdog function guarantees the program runs good. If anything that prevent PWM signal processing for 20ms, the watchdog resets the processor.

The watchdog times out every 20ms, and is feed by any PWM output. It reset the processor, if:

**No PWM (output) edge flip for 20ms, and**
**No USB connection to a PC**

If no PWM is detected in the input, there will be no output, and thus the watchdog will trigger and keep resetting the processor (until PWM input is connected)