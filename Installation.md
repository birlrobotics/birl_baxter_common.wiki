# Installation
1. Install **baxter_sdk** and **baxter_simulator**

   - [baxter_sdk](http://sdk.rethinkrobotics.com/wiki/Workstation_Setup) 

   - [baxter_simulator](http://sdk.rethinkrobotics.com/wiki/Simulator_Installation).

  Please follow the installation of **baxter_sdk** and **baxter_simulator** on the Rethink Robotics official website.  

  (You can check it after installation to find if you installed properly by a simple command):
    ````bash
    roslaunch baxter_gazebo baxter_world.launch 
    ```
 
2. Install the **birl_baxter_common** and **birl_baxter_simulator** repositories:
````
$ cd {your_baxter_work_space}/src // in my case ~/ros/indigo/baxter_ws/src
git clone https://github.com/birlrobotics/birl_baxter_common.git
git clone https://github.com/birlrobotics/birl_baxter_simulator.git
cd ..
catkin_make
````
 And finished! Enjoy it.
