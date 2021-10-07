# Part 1 Hardware 
## 1.1 List 
|Number| Name | Quantity |
|------------|--------------------|--------------------|
|1| MKS SERVO42C V1.0(include motor) |1|
|2| Adapter board(MKS APT) |1|
|3| 4pin motor cable |1|
|4| 6pin data cable |1|
|5| MKS Gen_L V1.x mainboard(include screen) |1|
|6| DC 12V-24V power supply |1|

The hardware list is shown in the figure below. 
![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image2/Hardware%20list(2).png)

## 1.2 Connection
1. The phase of the stepper motor is A+, A-, B+, B-, as shown in the figure below.

   Attention：If the line sequence is incorrect，The screen will always show “Phase Line Error！”. If this error occurs, please power off and adjust the motor line sequence（A+ A- B+ B-）.
![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image2/Connection.png)
2. The adapter board is connected with the MKS Gen_L V1.x board, as shown in the figure below.

   Pay attention to the direction of converter board（The EN pin of the adapter board is aligned with the EN pin of the MKS Gen_L V1.x board,then plug it in）
![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image2/EN.png)

3. The pin connection is shown in the following table.

|Number| MKS SERVO42C_v1.0 | MKS Gen_L V1.x |
|------------|--------------|--------------|
|1| V+ | VIN |
|2| Gnd | G |
|3| Com | VCC |
|4| En | EN |
|5| Stp | STP |
|6| Dir | DIR |

![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image1/3D%20printer%20and%20engraving%20machine%20wiring.png)
4.MKS Gen_L V1.x board is connected to 12V-24V DC power.

5.The hardware connection is shown in the figure below.
![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image2/Hardware%20connection.png)

# Part 2 Menu instruction
## 2.1 Attention point
* Try not to plug and unplug the 6p terminal with electricity to avoid damaging the board. Cut off the power first, plug it in and then turn it on!!!
* When the motor is powered on for the first time, it must to be calibrated.(motor without load)
* If the board is removed from the motor, it must to be calibrated again.

1.If an error message is show，please refer to part 3“err list”to fixed.

2.When the motor is calibrating ,it will turn round step by step，then invert a round step by step ,the screen will show‘Cal...’.It will take a minute.（If the motor jitter during calibration，It indicates that the wiring sequence is incorrect. Please adjust the wiring to fix it.）

<img src="https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image2/Calibration.png" width="600" height="600" />

## 2.2 The desciption of parameter
1.-0.0° - the angle of the motor shaft.(unit degree)

2.0.00err - the err of the motor shaft angle.

3.0clk -  the pulses have been received.

<img src="https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image2/Parameter%20description.png" width="600" height="600" />

## 2.3 Operating instruction
1.Equipped with 3 keys：

  Next ： move down.

  Enter ：Confirm.

  Menu ：Enter/exit parameter setting menu.

  As shown in the figure below:

![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image2/Keys.png)

2.How to View parameter 

  Press the “Menu” key to Enter the Menu 
 
  press the “Next” key to move to the sub-option 

  press the “Enter”key, then it show the value.

3.How to setting Parameter：

  Press the “Menu” key to Enter the Menu 

  press the “Next” key to move to sub-option 

  press the “Enter”key, it show the value.

  press the “Next” key to move to the value

  press the “Enter”key to set the value.

## 2.4 Menu introduction
1.CAL 
  Calibrate the motor.
  Make sure the MotType is Configure correctly.(default 1.8 °)

<img src="https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image2/CAL.png" width="600" height="600" />

2.MotType 
  Select stepper motor type.
  0.9 ° ：The motor is a 0.9 degree stepper motor
  1.8 ° ：The motor is a 1.8 degree stepper motor
  (Default: 1.8 °)
  (note: when MotType is changed ,the motor must be calibrated again)

<img src="https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image2/Select%20motor%20type.png" width="600" height="600" />

3.Mode 
  Control mode selection.

  CR_OPEN ：Open loop control mode, the motor run without encoder.

  CR_vFOC ：pulse(Stp,Dir) input mode.

  CR_UART ：Serial mode, you can run the motor by serial commands with usart.

  (Default: CR_vFOC)

<img src="https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image2/Mode.png" width="600" height="600" />

4.Ma 
   Set the operating current in CR_OPEN mode. 
   Note: The CR_vFOC and CR_UART mode will automatically adjust the current according to the load.
   (Default: 1200)

<img src="https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image2/MA.png" width="600" height="600" />

5.MStep 
   Set subdivisions.

   Supports subdivision from 1 to 256. 

   (Default: 16)

   subdivisions 1, 2, 4, 8, 16, 32, 64, 128, and 256 can be set on the screen.

   Other subdivisions such as 67 subdivisions need to be set by sending commands through the serial port.Please refer to the section‘Serial communication’.
