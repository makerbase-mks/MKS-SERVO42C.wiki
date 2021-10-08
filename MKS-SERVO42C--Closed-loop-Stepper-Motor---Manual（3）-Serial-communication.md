# Part 1 Hareware 
## 1.1 List
|Number| Name | Quantity |
|------------|--------------------|--------------------|
|1| MKS SERVO42C V1.0(with motor) |1|
|2| 6pin data cable |1|
|3| CH340 MODULE |1|
|4| DC 12V-24V power supply |1|

The hardware list is shown in the figure below.

![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image3/Hardware%20list(3).png)

## 1.2 Connection
|Number| MKS SERVO42C V1.0 | CH340 MODULE |
|------------|--------------------|--------------------|
|1| TX | RX |
|2| RX | TX |
|3| GND | GND |
|4| 3V3| / |

The serial communication wiring diagram is as shown in the figure below:

![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image3/Single-machine.png)


![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image3/Multi-machine.png)

# Part 2 Software preparation
1. The serial communication assistant used can be downloaded through Github, as shown in the figure below.

![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image3/2-1.png)

![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image3/2-1(2).png)

2. The serial port assistant is shown in the figure below.

![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image3/2-2.png)

# Part 3 Serial communication format
1. The sending and receiving settings of the serial port assistant are hex, and command bytes are not prefixed with 0x.

2. The serial communication baud rate of the driver board 38400 is set on the UartBaud option

<img src="https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image2/38400.png" width="600" height="600" />

3. The serial ID(ex) of the driver board is set on the UartAddr option.
  Default : e0

<img src="https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image2/e0.png" width="600" height="600" />

4. For each command, do not send less or omit a parameter.

5. The returned data format is the high 8 bits first.

6. Returning ID 01 means that the command is correct, and returning ID 00 means that the command is wrong.

# Part 4 Serial communication description
  Note: Please set the serial port ID first.(default:e0)
	The default ID for the following chapters is e0.

## 4.1 Read parameter coommand
1. command 1 : e0 30 

   read the encoder value (the motor should be calibrated)

   Return e0 and the value(uint16_t) of encoder. The returned value ranges from 0 to FFFF.

   Example:

   Send 	e0 30

   return	e0 40 00

2. command 2 : e0 33 

   Read the number of pulses received

   Return e0 and the number of pulses(int32_t).

   Example:

   Send 	e0 33

   return	e0 00 00 01 00  	(256 pulses)

3. command 3 : e0 36  

   read the angle of the motor shaft.

   Return e0 and the angle(int32_t).

   The motor rotates one circle, the corresponding angle value range is 0~65535.

   Example:

   Send 	e0 36

   return	e0 00 00 40 00  	(angle 90 °)