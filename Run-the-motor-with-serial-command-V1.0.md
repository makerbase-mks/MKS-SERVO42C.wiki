# Applicable to MKS-SERVO42C-V1.0
# Configure the motor

1. Select “CR_UART”mode in the menu,as shown below.

   ![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image3/Select%20CR_UART%20mode.png)

2. Configure the baudrate, as shown below.

   ![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image3/Configure%20baudrate.png)

3. Configure the serial port ID, as shown below.

   <img src="https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image3/Configure%20serial%20ID.png" width="650" height="600" />

4. Configure the Uart Assistant

   Select the Channel; (such as COM5)

   Select the Baudrate; (such as 38400, Must be equal to motor baudrate)

   Recv Options: select “HEX”

   Send Options: select “HEX”

   As shown below:

   ![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/main/image/image3/Configure%20Uart%20Assistant.png)

# Read the angle of the motor shaft
   Send 	e0 36 

   return       E0 00 00 00 00

   As shown below:

   ![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/MKS-SERVO42C-V1.1/image/image3/e0-36.png)

# Run the motor forward/reverse
   Send      e0 f6 01

   return    E0 01

   The motor rotates forward in speed 1.

   As shown below:

   ![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/MKS-SERVO42C-V1.1/image/image3/e0-f6-01.png)

   Send       e0 f6 80

   return     E0 01

   The motor rotates reverse in speed 0.

   As shown below:

   ![](https://github.com/makerbase-mks/MKS-SERVO42C/blob/MKS-SERVO42C-V1.1/image/image3/e0-f6-81.png)