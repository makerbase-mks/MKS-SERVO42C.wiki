  This function must be run in CR_vFOC or CR_UART mode.

1. Power off the motor, rotate the motor to the zero point.

   ![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image2/5-1.png)

2. Power on the motor.

3. Set 0_Mode to “DirMode”.

   <img src="https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image2/5-3.png" width="600" height="600" />

4. Set “Set 0” to set the zero point.

   <img src="https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image2/5-6.png" width="600" height="600" />

5. Set 0_Speed to “2”

   <img src="https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image2/5-4.png" width="600" height="600" />

6. Set 0_Dir to “CW”.

   <img src="https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image2/Dir.png" width="600" height="600" />

   Note: If 0_Mode is set to “NearMode”,and the screen show “Back to Origin Fail!!!”. Please set 0_Dir to “CCW”,and try it again.

   <img src="https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image2/Zero-return%20error.jpg" width="600" height="600" />

7. Power off the motor, rotate the motor away from the zero point.

8. Power on, the motor will go back to the zero point.
