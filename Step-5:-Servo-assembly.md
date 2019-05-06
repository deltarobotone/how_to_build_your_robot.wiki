Please check [your tools](https://github.com/deltarobotone/how_to_build_your_robot/wiki/Step-1-:-Check-your-tools) and [your parts](https://github.com/deltarobotone/how_to_build_your_robot/wiki/Step-1-:-Check-your-parts) before you start with the servo assembly task.
## Step 5.1: Take the servo motors
[<img src="https://github.com/deltarobotone/image_database/blob/master/servo_assembly/servo_assembly%20(1).PNG" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/servo_assembly/servo_assembly%20(1).PNG)
***
## Step 5.2: Connect the servos
[<img src="https://github.com/deltarobotone/image_database/blob/master/servo_assembly/servo_assembly%20(2).PNG" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/servo_assembly/servo_assembly%20(2).PNG)
***
[<img src="https://github.com/deltarobotone/image_database/blob/master/servo_assembly/servo_assembly%20(3).PNG" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/servo_assembly/servo_assembly%20(3).PNG)
***
[<img src="https://github.com/deltarobotone/image_database/blob/master/servo_assembly/servo_assembly%20(4).PNG" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/servo_assembly/servo_assembly%20(4).PNG)
***
## Step 5.3: Prepare the Servolinks
[<img src="https://github.com/deltarobotone/image_database/blob/master/servo_assembly/servo_assembly%20(11).PNG" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/servo_assembly/servo_assembly%20(11).PNG)
***
[<img src="https://github.com/deltarobotone/image_database/blob/master/servo_assembly/servo_assembly%20(10).PNG" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/servo_assembly/servo_assembly%20(10).PNG)
***
## Step 5.4: Setupposition 0.0°
[<img src="https://github.com/deltarobotone/image_database/blob/master/servo_assembly/servo_assembly%20(5).PNG" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/servo_assembly/servo_assembly%20(5).PNG)
***
[<img src="https://github.com/deltarobotone/image_database/blob/master/servo_assembly/servo_assembly%20(6).PNG" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/servo_assembly/servo_assembly%20(6).PNG)
***
[<img src="https://github.com/deltarobotone/image_database/blob/master/servo_assembly/servo_assembly%20(7).PNG" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/servo_assembly/servo_assembly%20(7).PNG)
***
## Step 5.5: Put on the Servolinks
[<img src="https://github.com/deltarobotone/image_database/blob/master/servo_assembly/servo_assembly%20(8).PNG" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/servo_assembly/servo_assembly%20(8).PNG)
***
[<img src="https://github.com/deltarobotone/image_database/blob/master/servo_assembly/servo_assembly%20(13).PNG" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/servo_assembly/servo_assembly%20(13).PNG)
***
## Step 5.6: Adjust zero position
[<img src="https://github.com/deltarobotone/image_database/blob/master/drawings/drawings%20(15).PNG" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/drawings/drawings%20(15).PNG)

The servo motors of this robot are using an integrated control system without an access for users. Because of this the servo motors have to be adjust by the robot software. Because of the production process and the shaft form this step is required for a better positioning of the robot tool center point (tcp).

In the most cases the servolinks don*t match to the zero position perfectly like in the picture. So you have to adjust some offset values. In this step you learn how to set the offset values for the servo motors.

DeltaRobotOne (A, B, C, X, Y, Z, LCD)<br>

A = Offset Servo A (Degrees) : Default 0<br>

B = Offset Servo B (Degrees) : Default 0<br>

C = Offset Servo C (Degrees) : Default 0<br>

X = Offset TCP X (Millimeters) : Default 0<br>

Y = Offset TCP Y (Millimeters) : Default 0<br>

Z = Offset TCP Z (Millimeters) : Default 0<br>

LCD = I2C Adress Display : Default 0x27 / If your display doesn't work try adress 0x3F<br> 

## Steps to adjust the servo motors

1. **Load the sketch with the new values on the arduion system (FullSystemDemo)**
2. **Navigate to setupposition. The display show 0.0 position for every servo!**
3. **Check the positions of the three servos. Are the links in zero position?**
4. **Adjust the values for the servos (offset A,B,C)**
5. **Repeat this steps until the servolinks match the zero position or they are in nearest possible position to zero!**

Example:
* positive value = clockwise offset
* negative value =counterclockwise offset

* Servo A offset +3°
* Servo B offset -7°
* Servo C offset +1°

```c
DeltaRobotOne robot(3, -7, 1, 0, 0, 0, 0x27)
```

**Don't forget to load the sketch on the system every time you change the offset values!**

***

### The offset values are unique for every robot system. From now on you have to set this values in your sketch before using the robot. Don't forget to set the values in the examples of the library.

***
## Step 5.7: Setupposition 45.0°

Move the servolinks into 45° position by clicking the encoder button

[<img src="https://github.com/deltarobotone/image_database/blob/master/servo_assembly/servo_assembly%20(15).PNG" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/servo_assembly/servo_assembly%20(15).PNG)
***
[<img src="https://github.com/deltarobotone/image_database/blob/master/servo_assembly/servo_assembly%20(16).PNG" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/servo_assembly/servo_assembly%20(16).PNG)
***
## Step 5.8: Check the position

Check the position of the servolinks at this position. Take a triangle ruler to do this step. In the best case this position ist match 45° angle. If there is difference please note them by value and move on with the assembly.

[<img src="https://github.com/deltarobotone/image_database/blob/master/drawings/drawings%20(16).PNG" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/drawings/drawings%20(16).PNG)
***
[<img src="https://github.com/deltarobotone/image_database/blob/master/servo_assembly/servo_assembly%20(17).PNG" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/servo_assembly/servo_assembly%20(17).PNG)
***
[<img src="https://github.com/deltarobotone/image_database/blob/master/servo_assembly/servo_assembly%20(18).PNG" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/servo_assembly/servo_assembly%20(18).PNG)
***
## Step 5.9: Setupposition 90.0°

Move the servolinks into 90° position by clicking the encoder button

[<img src="https://github.com/deltarobotone/image_database/blob/master/servo_assembly/servo_assembly%20(19).PNG" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/servo_assembly/servo_assembly%20(19).PNG)
***
[<img src="https://github.com/deltarobotone/image_database/blob/master/servo_assembly/servo_assembly%20(20).PNG" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/servo_assembly/servo_assembly%20(20).PNG)
***
## Step 5.10: Check the position

Check the position of the servolinks at this position. Take a triangle ruler to do this step. In the best case this position ist matching 90° angle. If there is difference please note them and move on with the assembly.

[<img src="https://github.com/deltarobotone/image_database/blob/master/drawings/drawings%20(17).PNG" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/drawings/drawings%20(17).PNG)
***

### At this point you have a match with the zero position and some notes about 45° and 90° positions. Now you can find the best way to adjust your robot. It could be the best to find the lowest difference to to all positions! Adjust the values and do the steps again. If you are agreed to the positions of the servolinks move on with this tutorial.

***

## Step 5.11: Mount the servolinks
[<img src="https://github.com/deltarobotone/image_database/blob/master/servo_assembly/servo_assembly%20(21).PNG" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/servo_assembly/servo_assembly%20(21).PNG)
***
[<img src="https://github.com/deltarobotone/image_database/blob/master/servo_assembly/servo_assembly%20(22).PNG" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/servo_assembly/servo_assembly%20(22).PNG)
***
## Step 5.12: Mark the servos

In step 6 - layers assembly the servo motors are mounted without the circuit board. The offset values are matching with the servo. So you have to make shure that the servos are connect to the right ports again. 

[<img src="https://github.com/deltarobotone/image_database/blob/master/servo_assembly/servo_assembly%20(23).PNG" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/servo_assembly/servo_assembly%20(23).PNG)
***
[<img src="https://github.com/deltarobotone/image_database/blob/master/servo_assembly/servo_assembly%20(24).PNG" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/servo_assembly/servo_assembly%20(24).PNG)
***
## Step 5.13: Deconnect the servo motors
[<img src="https://github.com/deltarobotone/image_database/blob/master/servo_assembly/servo_assembly%20(2).PNG" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/servo_assembly/servo_assembly%20(2).PNG)
***
## Congratulations! You have assembled the servos successfully!

## [Next -> Step 6: Layers assembly](https://github.com/deltarobotone/how_to_build_your_robot/wiki/Step-6:-Layers-assembly)