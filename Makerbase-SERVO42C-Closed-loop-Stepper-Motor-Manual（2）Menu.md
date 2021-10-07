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
## 2.1 Attention points
* Try not to plug and unplug the 6p terminal with electricity to avoid damaging the board. Cut off the power first, plug it in and then turn it on!!!
* When the motor is powered on for the first time, it must to be calibrated.(motor without load)
* If the board is removed from the motor, it must to be calibrated again.

1.If an error message is show，please refer to part 3“err list”to fixed.

2.When the motor is calibrating ,it will turn round step by step，then invert a round step by step ,the screen will show‘Cal...’.It will take a minute.（If the motor jitter during calibration，It indicates that the wiring sequence is incorrect. Please adjust the wiring to fix it.）
