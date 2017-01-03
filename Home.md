# birl_baxter_common

# Purpose
This package is used for applying Baxter robot from rethink robotics inc to experiments of our lab, BIRL.
The package is an the extension from baxter_common, a package from the baxter sdk.

# New Features

![baxter](https://github.com/birlrobotics/birl_baxter_common/blob/master/media/baxter.png)

The environment for BIRL experiments includes as follows:
  1.  Asus xtion camera sensor and camera frame
  2. Table
  3. A Wacoh force torque sensor and its design
  4. A in house designed plastic camera gripper holder used for a camera snap assembly task
  5. A few other object models for the task

The number of tasks that we currently support are:
 1. A pick and place demo.
 2. A one arm snap assembly using a plastic camera mold with male and female parts. 

For more details, you can click: [New Feature documentation](https://github.com/birlrobotics/birl_baxter_common/wiki/New-Features-documentation)

# Dependencies
This package depends on baxter_common and baxter_simulator. So you must install the [baxter_sdk](http://sdk.rethinkrobotics.com/wiki/Workstation_Setup) and [baxter_simulator](http://sdk.rethinkrobotics.com/wiki/Simulator_Installation).

# Baxter SDK and Simulator Installation
1. Install 
- [baxter_sdk](http://sdk.rethinkrobotics.com/wiki/Workstation_Setup) 
- [baxter_simulator](http://sdk.rethinkrobotics.com/wiki/Simulator_Installation).

  Please follow the installation on the Rethink Robotics official website.  

  You can verify you have properly installed the repo, if you can launch the following: 
````
roslaunch baxter_gazebo baxter_launch 
```` 
 
2. Install the birl_baxter_common and birl_baxter_simulator repositories:
````
$ cd {your_baxter_work_space}/src // in my case ~/ros/indigo/baxter_ws/src
git clone https://github.com/birlrobotics/birl_baxter_common.git
git clone https://github.com/birlrobotics/birl_baxter_simulator.git
cd ..
catkin_make
````
That is all you need to do. Test it.

# Launch examples
For the box assembly task with baxter
````
roslaunch birl_sim_examples pa_box_gazebo.launch
````
or 
````
roslaunch birl_baxter_description pa_box_gazebo.launch
roslaunch birl_sim_examples pa_box.py
````

For the snap assembly task with baxter
````
roslaunch birl_sim_examples pa_snap_gazebo.launch
````
or 
````
roslaunch birl_baxter_description pa_snap_gazebo.launch
roslaunch birl_sim_examples pa_box.py
````

# Mechanical design source
To access the repo with the hardware design of the FT sensor, grippers, and objects, see: [birl_baxter_hands](https://github.com/birlrobotics/birl_baxter_hands)

# Learn more about BIRL
Our central baxter repository has more information about a variety of packages that we support: [BIRL Baxter](https://github.com/birlrobotics/birl_baxter/wiki)