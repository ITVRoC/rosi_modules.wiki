# Assumptions
- This package has been developed in `ROS Noetic` using `Python 3.10.X` in `pyenv`.
- The `catkin build` has been used for compiling the `catkin_ws` folder.

# Installing

1. Clone and install the [rosi_core](https://github.com/ITVRoC/rosi_core) package. Navigate to `catkin_ws/src` folder and do:
```
$ git clone https://github.com/ITVRoC/rosi_core
```
Then, compile the workspace `$ catkin build`.

2. Clone and install the [ros_kortex](https://github.com/Kinovarobotics/ros_kortex) package for controlling the Kinova Gen3 manipulator. Even if you are not going to use the robotic arm, this package is required for properly compiling the `rosi_modules`. Follow the instructions in their repository for installing the `ros_kortex`. The utilized branch is `noetic-devel`.

3. 

