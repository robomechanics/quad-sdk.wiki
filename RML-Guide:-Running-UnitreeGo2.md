This document is for internal RMl infrastructure, and is not relevant to external users. 

Refer to [The Unitree SDK Quickstart Guide]() for more detailed information on how to run the robot with the default firmware and how to handle the physical compoenents of the robot. 

### Initializing the Robot
- Connect the Battery to the side of the robot
- Arrange the legs in the neutral starting position. 
- From the remote computer, wait until the "Unitree AP" appears and connect to it with the standard lab password. 
Connect to the robot with (pwd 123): 
```
ssh unitree@192.168.8.101
```
- Set up the robot environment and optionally run the robot driver with inverse dynamics controller:
```
source launch_robot_env.sh
```
- Refer to [Launch, Node and Topic Structure](https://github.com/robomechanics/quad-software/wiki/3.-Launch,-Node,-and-Topic-Structure) for optional arguments to robot_driver if preferred over the bash script.

### Initializing the remote computer
- Before starting, make sure:
  - You are connected to the robot's wifi and have set a manual static IP of 192.168.8.102 if connected via ethernet or 192.168.8.103 if connected via wifi
  - `~/catkin_ws/src/quad-software` is a valid path (if not, just manually source whichever workspace you use)
- To run the source the environment, launch the visualization stack, and establish a heartbeat connection, open a new terminal and run the following (and optionally download/build new code, also declining to launch the remote driver will still set up your environment correctly)
```
source launch_remote_env.sh
```
- Refer to [Launch, Node and Topic Structure](https://github.com/robomechanics/quad-software/wiki/3.-Launch,-Node,-and-Topic-Structure) for optional arguments to remote_driver if preferred over the bash script.
- Press `Ctrl-C` to stop the run

### Networking FAQ
- UNDER CONSTRUCTION