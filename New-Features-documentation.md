# Documentation

## Purpose
This package is used for applying Baxter robot from rethink robotics inc to experiments of our lab,BIRL.
The package is of the extension from baxter_common,a package from baxter sdk.

## overview 

The environment for BIRL includes as followed:
  1. Asus xtion camera sensor and camera frame
  2. Table
  3. Force torque sensor and its design
  4. camera gripper and holder designed for camera snap assembly task
  5. some object model for task

![baxter](https://github.com/birlrobotics/birl_baxter_common/blob/master/media/baxter.png)

For more detail, you can click [New Feature documentation](https://github.com/birlrobotics/birl_baxter_common/wiki/New-Features-documentation)

## Asus xtion camera sensor and camera frame, table
Asus xtion is used for capturing the object position. And we do experiment on the table.

## Force torque sensor (**ft**)
The force torque sensor we use is a 6-axis force sensor (WEF-6A200-4-ECP) from WACOH company.

In the simulation evironment,we create a topic called 
   /ft_sensor_topic_right
   /ft_sensor_topic_left
They provide the force sensor data to the topics in simulation environment
you can try:
````
rostopic echo /ft_sensor_topic_right
rostopic echo /ft_sensor_topic_left
````
to get that ft data

In addition, we also have the force sensor data node in the real environment,which you can
get here [birl_sensor](https://github.com/birlrobotics/birl_sensors)

## camera gripper and holder 
camera gripper and holder are designed for camera snap assembly task.For the reason that baxter original gripper is not available to achieve our goal, we design our new gripper.

![camera_gripper](https://github.com/birlrobotics/birl_baxter_common/blob/master/media/gripper_camera_ft.png)

As you see in the picture,we have a camera frame to support the camera holder.The camera holder is a mold that hold the male camera snap.What's more,we have our special fingers to grasp that male camera snap.

## some object model for task
For our experiment object,we choose box and camera snap.

The box

![box](https://github.com/birlrobotics/birl_baxter_common/blob/master/media/box.png)


The snap

![snap](https://github.com/birlrobotics/birl_baxter_common/blob/master/media/snap.png)


And there will be more objects for our future experiments.