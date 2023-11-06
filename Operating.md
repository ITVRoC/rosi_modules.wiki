# Assumptions
- This page considers that the `rosi_core` and `rosi_modules` are properly up and running considering the steps described in the [Installing](https://github.com/ITVRoC/rosi_modules/wiki/Install) and [Run](https://github.com/ITVRoC/rosi_modules/wiki/Run) wiki pages.

# Enabling the Modules
After running the `rosi_bringup/modules2.launch` launch file, the nodes are running but not yet enabled. The last message in the ROSI computer terminal should be 
```
[INFO] Press Start + Select to enable operation.
```
Therefore, press the Start + Select buttons to enable the nodes:
![f1](https://github.com/ITVRoC/rosi_modules/blob/main/wiki/figs/f1.png)


The next message in the terminal informs the current operation mode.


# Operation modes
The `rosi_modules` provides four operation modes to control the ROSI chassis:
- MODE A `base_flp_jnt_spc`  - Flippers in manual mode. 
- MODE B `base_flp_base_spc` - Chassis in manual mode.
- MODE C `base_posture_cntrl` - Chassis attitude controller.
- MODE D `gen3` - Controlling the embedded Kinova Gen3 robotic arm.

Each mode can be activated by pressing its respective digital directional button in the joystick:

![f2](https://github.com/ITVRoC/rosi_modules/blob/main/wiki/figs/f2.png)


# Navigation commands
In Modes A, B, and C, the left analogic stick issues navigation commands to ROSI, comprising moving forwards/backwards and turning around its vertical axis.

![f3](https://github.com/ITVRoC/rosi_modules/blob/main/wiki/figs/f3.png)










