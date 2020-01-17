This page is about the kinematics of Delta-Robot One. If you want to know something about of the robot movement that means the calculation of the servo angles check out the following explanations. But no worrys! This is not complicated mathematics. The main advantage of this robot is that all things we have to use are basic geometric functions.

Delta-Robot One belongs to the family of parallel robots. A delta robot has three actuated joints (here servo motors) and three degrees of freedome that means the effector/Tool Center Point(TCP) can move in three directions. This delta robot could move on x,y,z-axis of the coordinate system. In other words forwards(x-) / backwards(x+), left(-y) / right(y+) and up(z-) / down(z+).

Moving the robot means changing the position of the Tool Center Point(TCP). The TCP is defined in the middle of the effector (for this robot). If a tool like a gripper or something is mounted on the effector the TCP has to be modified on a real robot.

The following picture explaines the movement of the TCP. The position of the TCP depends always on the base coordinate system of the robot (Robot Root). In case of Delta-Robot One this system is defined in the middle of the robot body on the level of the servo motor axis.

[<img src="https://github.com/deltarobotone/image_database/blob/master/mechanic_drawings/mechanic_drawings%20(11).png" width="500">](https://raw.githubusercontent.com/deltarobotone/image_database/master/mechanic_drawings/mechanic_drawings%20(11).png)

To move the TCP of the robot we need to define the target position of the robot. We have to define the values for every axis:

posX = forwards(TCPx-) / backwards(TCPx+)

posY = left(-TCPy) / right(TCPy+)

posZ = up(TCPz-) / down(TCPz+)

Later this are the target position in your robot move function you can use in your code. We also need the servo motor position to calculate the right servo motor control angle. Let's define a function called "deltakinematic" with the needed parameters:

```c
deltakinematic(float posX, float posY, float posZ, char servo).
```

The next picture shows the coorinate systems Robot Root and Tool Center Point, the servo motor, the mounted servolink, two effector links and the effector. For this explanation only one robot arm is visible. There are some lines that form a triangles. This triangles we want to calculate. Our goal is to find out the three angles alpha, beta and the servo control angle gamma.
 
[<img src="https://github.com/deltarobotone/image_database/blob/master/mechanic_drawings/mechanic_drawings%20(6).png" width="700">](https://raw.githubusercontent.com/deltarobotone/image_database/master/mechanic_drawings/mechanic_drawings%20(6).png)

[<img src="https://github.com/deltarobotone/image_database/blob/master/mechanic_drawings/mechanic_drawings%20(12).png" width="700">](https://raw.githubusercontent.com/deltarobotone/image_database/master/mechanic_drawings/mechanic_drawings%20(12).png)

First we do the easiest part enter the fix lengths of the robot kinematics. This are the lengths given from the mechanical parts shown in the mechanical drawings:

Robot Root -> Servo motor axis: 31 mm

Servo motor axis -> joints of servolink: 50 mm

Joints of servolink -> joints of endeffector: 90 mm

Joints of endeffector -> TCP: 15 mm

[<img src="https://github.com/deltarobotone/image_database/blob/master/mechanic_drawings/mechanic_drawings%20(7).png" width="700">](https://raw.githubusercontent.com/deltarobotone/image_database/master/mechanic_drawings/mechanic_drawings%20(7).png)

[<img src="https://github.com/deltarobotone/image_database/blob/master/mechanic_drawings/mechanic_drawings%20(13).png" width="700">](https://raw.githubusercontent.com/deltarobotone/image_database/master/mechanic_drawings/mechanic_drawings%20(13).png)

The next part is the calculation of the first angle alpha. We have a triangle with a right angle an two given sides. So we can easily use a trigonomic function. In this case the a arctangent can be used to get the needed angle. The first calculations of lenght1 depends on the given lengths a,d and the goal position of the Tool center Point TCPy (y). The second calculation to get angle alpha is the arctangent function using the goal position of the Tool center Point TCPz (z) and the calculated length1.

Transfering this mathematics to programmcode (arduino c/c++) using the atan2 function of the build in mathematics library. Change the angle form radiant to degree with 360/2*PI.  

[<img src="https://github.com/deltarobotone/image_database/blob/master/mechanic_drawings/mechanic_drawings%20(8).png" width="700">](https://raw.githubusercontent.com/deltarobotone/image_database/master/mechanic_drawings/mechanic_drawings%20(8).png)

[<img src="https://github.com/deltarobotone/image_database/blob/master/mechanic_drawings/mechanic_drawings%20(15).png" width="400">](https://raw.githubusercontent.com/deltarobotone/image_database/master/mechanic_drawings/mechanic_drawings%20(15).png)

```c
float length1 = (length.a - length.d + y);
float alpha = (360.0F / (2.0F * PI))*(atan2(z, length1));
```

[<img src="https://github.com/deltarobotone/image_database/blob/master/mechanic_drawings/mechanic_drawings%20(14).png" width="700">](https://raw.githubusercontent.com/deltarobotone/image_database/master/mechanic_drawings/mechanic_drawings%20(14).png)

```c
float lenght2 = sqrt(pow(length.c, 2.0F) - pow(x, 2.0F));
```

The next angle we want to calculate is beta. In this case we have no right angle so we have to use the cosine theorem. But before we can use this theorem for calculation of an angle it is required to know the length of all three sides.

[<img src="https://github.com/deltarobotone/image_database/blob/master/mechanic_drawings/mechanic_drawings%20(9).png" width="700">](https://raw.githubusercontent.com/deltarobotone/image_database/master/mechanic_drawings/mechanic_drawings%20(9).png)

```c
float length3 = sqrt(pow(length1, 2.0F) + pow(z, 2.0F));
float beta = (360.0F / (2.0F * PI))*(acos((pow(lenght3, 2) 
- pow(length2, 2.0F) - pow(length.b, 2.0F)) / (-2.0F * length2 * length.b)));
```

[<img src="https://github.com/deltarobotone/image_database/blob/master/mechanic_drawings/mechanic_drawings%20(10).png" width="700">](https://raw.githubusercontent.com/deltarobotone/image_database/master/mechanic_drawings/mechanic_drawings%20(10).png)

```c
float gamma = 180.0F - alpha - beta;
```

[<img src="https://github.com/deltarobotone/image_database/blob/master/mechanic_drawings/mechanic_drawings%20(16).png" width="700">](https://raw.githubusercontent.com/deltarobotone/image_database/master/mechanic_drawings/mechanic_drawings%20(16).png)

```c
if (servo == 'A')
	{
		x = posX;
		y = posY;
		z = posZ;
	}

	if (servo == 'B')
	{
		x =  (cos(pi120)*(posX)) + (sin(pi120)*(posY));
		y = -(sin(pi120)*(posX)) + (cos(pi120)*(posY));
		z = posZ;
	}

	if (servo == 'C')
	{
		x =  (cos(pi240)*(posX)) + (sin(pi240)*(posY));
		y = -(sin(pi240)*(posX)) + (cos(pi240)*(posY));
		z = posZ;
	}
```

# Full code: move.cpp

```c
float DeltaRobot::Move::deltakinematic(float posX, float posY, float posZ, char servo)
{
	float x = 0.0F, y = 0.0F, z = 75.0F;
	float pi120 = 120.0F * (PI / 180.0F);
	float pi240 = 240.0F * (PI / 180.0F);

	if (servo == 'A')
	{
		x = posX;
		y = posY;
		z = posZ;
	}

	if (servo == 'B')
	{
		x =  (cos(pi120)*(posX)) + (sin(pi120)*(posY));
		y = -(sin(pi120)*(posX)) + (cos(pi120)*(posY));
		z = posZ;
	}

	if (servo == 'C')
	{
		x =  (cos(pi240)*(posX)) + (sin(pi240)*(posY));
		y = -(sin(pi240)*(posX)) + (cos(pi240)*(posY));
		z = posZ;
	}

	float length1 = (length.a - length.d - y);
        float alpha = (360.0F / (2.0F * PI))*(atan2(z, length1));

	float lenght2 = sqrt(pow(length.c, 2.0F) - pow(x, 2.0F));

	float length3 = sqrt(pow(length1, 2.0F) + pow(z, 2.0F));

	float beta = (360.0F / (2.0F * PI))*(acos((pow(lenght3, 2) - pow(length2, 2.0F) - pow(length.b, 2.0F)) / (-2.0F * length2 * length.b)));


	float gamma = 180.0F - alpha - beta;

	return gamma;
}
```