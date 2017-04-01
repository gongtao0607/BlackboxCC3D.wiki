# Connection
## Overall Diagram:
![Wiring of a CC3D Atom](https://github.com/gongtao0607/BlackboxCC3D/raw/master/Docs/Connection.jpg)
```
DSM2 Satellite   OpenLog
      |             |
      |-------------|
      |             |
      |       BlackboxCC3D -- Servo/ESC/RPM Sensor
      |             |
  FBL_GYRO----------|
```
## PWM/RPM signals:
```
(FBL GYRO)  ((RX Port)  (Output Port))  (Servo/ESC/Sensor)
    CH1   ->   S1 IN -->>   S1 OUT    ->    Servo 1
    CH2   ->   S2 IN -->>   S2 OUT    ->    Servo 2
    CH3   ->   S3 IN -->>   S3 OUT    ->    Servo 3
    CH4   ->   S4 IN -->>   S4 OUT    ->    Servo 4
    CH5   ->   S5 IN -->>   S5 OUT    ->    ESC
    RPM   <-   S6 IN <<--   S6 OUT    <-    RPM Sensor
```

*Note that the pass-through direction for S6 is reversed, since the RPM signal usually send from a male type connector (RPM sensor), to a female type connector (gyro RPM sensor port). Also remember only S1 IN and S1-6 OUTs have power connectors.*

## DSM2 satellite:
Connect only the RX wire of Main Port to a satellite signal. (Make a joint cable).
```
Satellite ------- (-) FBL Gyro
          ------- (+)
          ---|--- (S)
             |
        BlackboxCC3D
```
![Wiring](https://github.com/gongtao0607/BlackboxCC3D/raw/master/Docs/Satellite%20Y%20cable.jpg)

## OpenLog:
The OpenLog module need to connect to the Main Port for data storage. 3 wires (GND, VCC, TX) should connect to the OpenLog (GND, VCC, *RX*). The RX wire of the Main Port, however, should connect to the satellite receiver.

## USB:
The USB port can be used to monitor real-time data. The USB is emulated as a CDC device, by using a Serial Monitor, you should be able to see the sampled data. 

*PWM input must keep connected, otherwise the processor will be reset by watchdog and USB won't work. Read [Fault-tolerant](https://github.com/gongtao0607/BlackboxCC3D/wiki/Fault-tolerant)*
![USB-CDC](https://github.com/gongtao0607/BlackboxCC3D/raw/master/Docs/USB%20CDC.PNG)