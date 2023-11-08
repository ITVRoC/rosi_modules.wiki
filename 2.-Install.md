# Assumptions
- This package has been developed in `ROS Noetic` using `Python 3.10.X` in `pyenv`.
- The `catkin build` has been used for compiling the `catkin_ws` folder.
- The ROSI computer should have the `can` drive up and running.

# Installing in the ROSI computer

In the ROSI computer, do the following:

1. Clone and install the [rosi_core](https://github.com/ITVRoC/rosi_core) package. Navigate to `catkin_ws/src` folder and do:
```
$ git clone https://github.com/ITVRoC/rosi_core
```
Then, compile the workspace `$ catkin build`.

2. Clone and install the [ros_kortex](https://github.com/Kinovarobotics/ros_kortex) package for controlling the Kinova Gen3 manipulator. Even if you are not going to use the robotic arm, this package is required for properly compiling the `rosi_modules`. Follow the instructions in their repository for installing the `ros_kortex`. The utilized branch is `noetic-devel`.

3. Clone and install this repository. Navigate to `catkin_ws/src` folder and do:
```
$ git clone https://github.com/ITVRoC/rosi_modules
```

4. Remember to source the `catkin_ws/devel/setup.bash` for enabling the nodes in your terminal.

That's it! The required packages should be ready-to-use in the ROSI computer.


# Installing in the base computer

For a common user, there is no need to install this package on the base computer. It needs only the `joy_node`, which can be installed using `$ sudo apt install ros-<$ROS-DISTRO>-joy`. Then, you can just create a simple launch file as [this one](https://github.com/ITVRoC/rosi_modules/blob/main/rosi_bringup/launch/joy_only.launch) for running the joystick with the adequate properties.

For a developer, you should perform steps 2 and 3 for installing the `rosi_modules` on your computer. The advantage is that you can edit and implement the codes in your computer, and further testing them directly in ROSI. 




