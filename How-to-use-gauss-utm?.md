### How to use gauss-utm?

In order to show how the gauss-utm can be used, we are going to describe step by step how to run a simulation.


1. First of all, be sure that you have your local gauss repository updated:

```
$ git fetch –all
$ cd ~/catkin_ws/
$ catkin build
```
2. Choose a JSON configuration file located in the folder: usp_nodes/db_manager/config.
This JSON file is in charge of the operations definitions taking into account flight plans, operational volume, fligth geometry volume, ICAO address...etc. We will use for our example the file usp_nodes/db_manager/config/loss_separation.json.

3. Choose a YAML configuration file located in the folder: usp_testers/config. In this file we decide what JSON file are going to use and we define some other parameters for the simulation. We will use for our example the file usp_testers/config/madrid/loss_separation.yaml.

4. At the beginning, we do not have to change anything in the configuration files but it is important to know where there are just in case you want to test other cases.

5. Run the simulation related to those configuration files. The use case is: Two UAS are flying their operation when UTM detects a violation of the safety distance between then. Therefore, the UTM propose different alternative solutions to avoid the conflict and the user have to accept the alternative flight plan. The launch simulation files are placed in gauss_tools/launch. 

Before launching maybe you need to compile this line:

```
$ source ~/catkin_ws/devel/setup.bash

```


```
$ roslaunch gauss_tools sim_gauss_utm.launch

```
6. You can see on terminal the UTM working and in the RVIZ visulizer the UAS, flight plans, Operation Volumes, Alternatives flight plans...etc.