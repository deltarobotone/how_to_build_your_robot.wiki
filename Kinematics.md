[<img src="https://github.com/deltarobotone/image_database/blob/master/mechanic_drawings/mechanic_drawings%20(11).png" width="500">](https://raw.githubusercontent.com/deltarobotone/image_database/master/mechanic_drawings/mechanic_drawings%20(11).png)

[<img src="https://github.com/deltarobotone/image_database/blob/master/mechanic_drawings/mechanic_drawings%20(6).png" width="700">](https://raw.githubusercontent.com/deltarobotone/image_database/master/mechanic_drawings/mechanic_drawings%20(6).png)

[<img src="https://github.com/deltarobotone/image_database/blob/master/mechanic_drawings/mechanic_drawings%20(7).png" width="700">](https://raw.githubusercontent.com/deltarobotone/image_database/master/mechanic_drawings/mechanic_drawings%20(7).png)

[<img src="https://github.com/deltarobotone/image_database/blob/master/mechanic_drawings/mechanic_drawings%20(8).png" width="700">](https://raw.githubusercontent.com/deltarobotone/image_database/master/mechanic_drawings/mechanic_drawings%20(8).png)

[<img src="https://github.com/deltarobotone/image_database/blob/master/mechanic_drawings/mechanic_drawings%20(9).png" width="700">](https://raw.githubusercontent.com/deltarobotone/image_database/master/mechanic_drawings/mechanic_drawings%20(9).png)

[<img src="https://github.com/deltarobotone/image_database/blob/master/mechanic_drawings/mechanic_drawings%20(10).png" width="700">](https://raw.githubusercontent.com/deltarobotone/image_database/master/mechanic_drawings/mechanic_drawings%20(10).png)

# Full code: move.cpp

```c
float DeltaRobot::Move::deltakinematic(float posX, float posY, float posZ, char servo)
{
	float x = 0.0F, y = 0.0F, z = 75.0F;
	float pi120 = 120.0F * (PI / 180.0F);
	float pi240 = 240.0F * (PI / 180.0F);

	posX =  (cos(PI)*(posX)) + (sin(PI)*(posY));
	posY = -(sin(PI)*(posX)) + (cos(PI)*(posY));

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

	float lenght1 = sqrt(pow(length.c, 2.0F) - pow(x, 2.0F));
	float length2 = (length.a - length.d + y);
	float length3 = sqrt(pow(length2, 2.0F) + pow(z, 2.0F));

	float alpha = (360.0F / (2.0F * PI))*(atan2(z, length2));
	float gamma = (360.0F / (2.0F * PI))*(acos((pow(lenght1, 2) - pow(length3, 2.0F) - pow(length.b, 2.0F)) / (-2.0F * length3 * length.b)));
	float theta = 180.0F - alpha - gamma;

	return theta;
}
```