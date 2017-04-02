Couldn't fix my tail wagging -- tail wags in a pitch pump. Here goes the Blackbox! 

The channels are: 
* Time
* *Tail Servo*
* Cyclic Servo 1
* Cyclic Servo 2
* Cyclic Servo 3
* *Throttle output (after VBar governor)*
* RPM (ESC commutate frequency)
* *Yaw Integral*
* Pitch Integral
* Roll Integral
* TX Channel Throttle (I set to use TX Throttle Curve in VBAR governor, so I have more parameters to tune)
* TX Channel Aileron
* TX Channel Elevator
* TX Channel Rudder
* TX Channel AUX1 (Bank selection)
* *TX Channel Collective*
* TX Channel Governor present (target RPM)

![Tuning Case](https://github.com/gongtao0607/BlackboxCC3D/raw/master/Docs/Tuning%20Case%201%20Noted.png)

We know during a pitch pump, the governor increases the throttle because of RPM drop (or a throttle curve feed forward). The. So the channels we are interested are: Tail servo; Throttle output; Yaw Integral; and Collective Pitch (where we identify a pitch pump). They are marked *Italic* in the list.

From the plot we can tell, at the beginning of a pitch pump, everything is good. There's even a slight bit over correction (too high collective-tail precomp). However after tail servo runs to maximum value, the tail yaw another direction, around 20 degree. So we now know the problem is the limitation from the tail: too much torque and the full travel of the tail is not enough. The plot also indicates a too-high P gain

Solution:
* Reduce pitch addition in governor (can cause RPM drop). In my case, that's to make the throttle curve less steep
* Optimize tail: squeeze little space of travel limit and mechanical limit
* Increase headspeed, which gives me a stronger tail.
* Use larger tail blade, also a stronger tail