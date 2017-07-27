# birl_baxter_common

# Purpose
This package is used for applying Baxter from rethink robotics inc in experiments of our lab, [BIRL](https://github.com/birlrobotics/birl_baxter/wiki).
It is an the extension from [baxter_common](https://github.com/RethinkRobotics/baxter_common), a package from the baxter sdk.

# New Features

![baxter](https://github.com/birlrobotics/birl_baxter_common/blob/master/media/full.png)

New features for baxter simulation environment compared to the default one:

  -  Asus xtion camera sensor and camera frame
  -  Experimental table
  -  WACOH force torque sensor and its design
  -  A in-house designed plastic camera gripper holder used for a camera snap assembly task

For more details, you can click: [New Feature documentation](https://github.com/birlrobotics/birl_baxter_common/wiki/New-Features-documentation)

For more details, you can click: [New Feature documentation](https://github.com/birlrobotics/birl_baxter_common/wiki/New-Features-documentation)

# Dependencies

This package depends on baxter_common and baxter_simulator. So you must finish installation of [baxter_sdk](http://sdk.rethinkrobotics.com/wiki/Workstation_Setup) and [baxter_simulator](http://sdk.rethinkrobotics.com/wiki/Simulator_Installation).



# Learn More
If you want to look into the raw files, you can find the files blow:

Environment raw **launch** files, you can find the launches files here:
````
roscd birl_baxter_description/launch
````

Manipulation **examples** file, you can find here:
````
roscd birl_sim_examples/scripts
````

**URDF** file, you can find here
````
roscd birl_baxter_description/urdf
````

# Mechanical Design Source
To access the repo with the hardware design of the FT sensor, grippers, and objects, see: [birl_baxter_hands](https://github.com/birlrobotics/birl_baxter_hands)

# Learn More About BIRL
Our central baxter repository has more information about a variety of packages that we support: [BIRL Baxter](https://github.com/birlrobotics/birl_baxter/wiki)