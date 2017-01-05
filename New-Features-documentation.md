# Documentation

# New Features
![baxter](https://github.com/birlrobotics/birl_baxter_common/blob/master/media/full.png)

The environment for BIRL experiments includes as follows:
  - Asus xtion camera sensor and camera frame
  - Table
  - WACOH force torque sensor and its design
  - A in house designed plastic camera gripper holder used for a camera snap assembly task
  - A few other object models for the tasks

A number of tasks that we currently offer：
- **Task1**: A one-arm box assembly
    
  **[Description]**: Try to assembly the male box on the female box with one arm.

- **Task2:** A one-arm snap assembly using a plastic camera mold with male and female parts

  **[Description]:** Try to assembly the male snap on the female snap using a plastic camera mold with one arm

- **Task3:** Pick and place the box

  **[Description]:** Pick and place the box on the table with two goals.


## Asus xtion camera sensor and camera frame, table
Asus xtion is used for capturing the object position. And we do experiment on the table.

## Force Torque Sensor (**FT**)
The FT we use is a 6-axis force sensor (WEF-6A200-4-ECP) from WACOH company.

In the simulation evironment,we create two topic called: 
   /wrench/filtered/left
   /wrench/filtered/right

you can try commands like below to debug the data:
````
rostopic echo /wrench/filtered/left
rostopic echo /wrench/filtered/right
````
This is an example command to plot the data.
````
rosrun rqt_plot rqt_plot /wrench/filtered/left/wrench/force
````

In addition, we also have the force sensor data node in the real environment,which you can
get here [birl_sensor](https://github.com/birlrobotics/birl_sensors)

## Camera Gripper and Holder 
camera gripper and holder are designed for camera snap assembly task.For the reason that baxter original gripper is not available to achieve our goal, we design our new gripper.

![camera_gripper](https://github.com/birlrobotics/birl_baxter_common/blob/master/media/gripper_camera_ft.png)

As you see in the picture,we have a camera frame to support the camera holder.The camera holder is a mold that hold the male camera snap.What's more,we have our special fingers to grasp that male camera snap.

## Some Object Model for Tasks
For our experiment object,we choose box and camera snap.

The box

![box](https://github.com/birlrobotics/birl_baxter_common/blob/master/media/box.png)


The snap

![snap](https://github.com/birlrobotics/birl_baxter_common/blob/master/media/snap.png)


And there will be more objects for our future experiments!