Every robot has a limited space which the tool center point (TCP, in the middle of the effector) could move. It's called the workingspace. For this smart little robot the workingspace is not much but enough for some tasks. We limited the workingspace at the standard configuration in four different levels with a specific radius and a specific height. The robot could not damage itself. Before the effector could contact the parts of the base or the pillars the robot stops and print out a waring message on the display. 

| Level | Radius (mm) | z-axis min (mm) |  z-axis max (mm) |
| --- | --- | --- | --- |
| 1 | 25 | 70 | 79.99 |
| 2 | 45 | 80 | 99.99 |
| 3 | 37,5 | 100 | 119.99 |
| 4 | 15 | 120 | 129.99 |

You can use the [workingspace example](https://github.com/deltarobotone/one_system_library/wiki/Workingspace) to move the robot TCP around the working area.

You could change the workingspace limits by yourself. Check out the [kinematics example](https://github.com/deltarobotone/one_system_library/blob/master/examples/Kinematics/Kinematics.ino).

The next picture discribes the workingspace of the robot:

[<img src="https://github.com/deltarobotone/how_to_build_your_robot/blob/master/deltarobotone/PNG/Workingspace.png" width="1000">](https://raw.githubusercontent.com/deltarobotone/how_to_build_your_robot/master/deltarobotone/PNG/Workingspace.png)