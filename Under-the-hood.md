This section elaborates on the ROS algorithms that have been implemented for controlling ROSI

The algorithms are categorized into nine groups, each detailed in the following subsections. Within each group, there is an illustrative depiction showcasing the structure and relationship among its internal components. The figures follow a color code to distinguish the types of components:

* Red boxes denotes physical components or external modules.
* Green boxes represent ROS nodes. The upper term is the package name, and the lower term is the node name.
* Blue boxes signify \gls{ros} topics. The upper term is the \gls{ros} topic address, while the lower term is the type of the message.
* Yellow diamonds are interconnections coded by letters, symbolizing the flow of data between the groups.


## ROSI controller input
![f1](https://github.com/ITVRoC/rosi_modules/blob/main/wiki/figs/ros1.png)

## IMU input
![f1](https://github.com/ITVRoC/rosi_modules/blob/main/wiki/figs/ros2.png)


## Flipper touch detection
![f1](https://github.com/ITVRoC/rosi_modules/blob/main/wiki/figs/ros3.png)

## Ground interaction model
![f1](https://github.com/ITVRoC/rosi_modules/blob/main/wiki/figs/ros4.png)


## Manual commands
![f1](https://github.com/ITVRoC/rosi_modules/blob/main/wiki/figs/ros5.png)


## Chassis controller
![f1](https://github.com/ITVRoC/rosi_modules/blob/main/wiki/figs/ros6.png)


## Flippers lever management
![f1](https://github.com/ITVRoC/rosi_modules/blob/main/wiki/figs/ros7.png)



## Traction management
![f1](https://github.com/ITVRoC/rosi_modules/blob/main/wiki/figs/ros8.png)


## ROSI controller output
![f1](https://github.com/ITVRoC/rosi_modules/blob/main/wiki/figs/ros9.png)
