### How to build and install gauss-utm?

The installation is done under **Ubuntu 16.04** with **ROS Kinetic**

1. Follow the [instructions](https://github.com/grvcTeam/grvc-ual/wiki/How-to-build-and-install-grvc-ual) for install and build the [GRVC UAV abstraction layer](https://github.com/grvcTeam/grvc-ual) on release 3.0. (Instead of catkin_make, you can use catkin build to compile).

2. Change from ual master branch to branch **fixed_wing**
```
$ cd ~/catkin_ws/src/grvc-ual
$ git checkout fixed_wing
```
3. Follow these [instructions](https://github.com/grvcTeam/grvc-ual/wiki/Setup-instructions:--PX4-SITL-(v1.7.3)-(OLD)) to install **SITL PX4** if you want to do simulations.

4. Follow these [instructions](https://github.com/hecperleo/upat_follower) which is a **UAV Path And Trajectory Follower**.

5. Clone this repository in your workspace.
```
$ cd ~/catkin_ws/src
$ git clone https://github.com/grvcTeam/gauss.git
```
6. Install some extra dependencies.
```
$ sudo apt-get install ros-kinetic-mqtt-bridge
```
7. Build and source your workspace.
```
$ cd ~/catkin_ws
$ catkin build
```


