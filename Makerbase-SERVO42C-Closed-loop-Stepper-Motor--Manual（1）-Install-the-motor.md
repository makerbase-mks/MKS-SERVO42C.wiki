# Part 1 Product introduction
MKS SERVO42C is an upgraded version of MKS SERVO42B, It built-in Field-Oriented Control algorithm , position/speed/ torque closed-loop ,4 Half bridge driver with 8 MOSFET, it makes the motor quieter, lower vibration and Lower calorific. it supports serial port control.

## 1.1 Hardware interface description
![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image1/Positive%20description.png)
## 1.2 Features
1. Easy to install and wire.
2. Position/speed/ torque  closed-loop , it can run at high speed without losing step.
3. Field-Oriented Control , low noise ,low vibration and Low calorific.
4. 4 Half bridge driver with 8 MOSFET, high operating efficiency.
5. 14bit magnetic encoder，high angle resolution.
6. Support 1-256 subdivision, odd subdivision (such as 11 subdivision) is also available.
7. Support motors with 0.9 degree or 1.8 degree .
8. Maximum speed 1000RPM.
9. With ustart interface,you can connect the comupter by serial port,for parameter adjustment and query. 
# Part 2 Install the motor
## 2.1 Hardware list
| MKS SERVO42C PCBA | 1      |
|--------| -------------|
| Adapter board (MKS APT) | 1      |
| Hexagon socket screw | 4      |
| ABS gasket| 4      |
| 6*2.5 Radial Magnet | 1      |
| Allen wrench – M3 | 1      |
| 6pin Data Cable | 1      |
| 4pin Motor Cable | 1      |
| NEMA17 stepper motor | 1      |

The hardware list is shown in the figure below. 

![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image1/Hardware%20list.png)

## 2.2 Phase line
1.The resistance of the motor phase A (A+/A-) is about 5.0Ω.

  The resistance of the motor phase B (B+/B-) is about 5.0Ω.

Important note:  please confirm the phase A and phase B of the motor by a multimeter , as shown below.

![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image1/A%2B%20A-.png)

![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image1/B%2B%20B-.png)

If the motor phase is wrong，The screen will always show “Phase Line Error！”, please power off and adjust the motor wiring sequence（A+ A- B+ B-）.

2.if the sequence of your motor is different from the 4pin motor cable, please adjust it by yourself. Motor cable wiring sequence adjustment method：

①　Poking the end of the stub 6P with toothpicks/tweezers.

②　Plugging it back in according to the other motor line sequence in the picture.

![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image1/Motor%20line%20sequence.png)
## 2.3 Install the motor 
1.Fix the magnet：

①glue：3M glue (preferred), 502 glue, etc. 

②The magnet should stick to the middle of the motor shaft as near as possible, the magnet shoule be laid flat.

③Make sure the magnet is firmly attached.

![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image1/Glue%20the%20magnet.png)

2. Put the gasket on the screw holes：

 The default size of the gasket is 3×7×2 mm.

![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image1/Place%20the%20gasket.png)

3. Fix the PCBA board
4. Screw the screws
(The length of screws is 40mm.)
5. plug in the 4pin motor cable.
6. The motor has been installed, as shown below.

![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image1/Install%20the%20motor.png)

# Part 3 Modules wiring description
## 3.1 3Dprinter/engraving machine wiring
Pay attention to the direction of the adapater board（The EN pin of the adapater board is aligned with the EN pin of the MKS GEN_L board,then plug it in）
![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image1/3D%20printer%20and%20engraving%20machine%20wiring.png)
## 3.2 STM32 board wiring
![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image1/STM32%20board%20wiring.png)
## 3.3 Arduino board wiring
![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image1/Arduino%20board%20wiring.png)
## 3.4 PLC wiring
![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image1/PLC%20wiring.png)

Thanks for reading!

https://github.com/makerbase-mks/MKS-SERVO42C
