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
- Mode A `base_flp_jnt_spc`  - Flippers in manual mode. 
- Mode B `base_flp_base_spc` - Chassis in manual mode.
- Mode C `base_posture_cntrl` - Chassis attitude controller.
- Mode D `gen3` - Controlling the embedded Kinova Gen3 robotic arm.

Each mode can be activated by pressing its respective digital directional button in the joystick:

![f2](https://github.com/ITVRoC/rosi_modules/blob/main/wiki/figs/f2.png)


**Note:** Prior to activating Modes B and C, the flippers have to be manually set in a proper position. Refer to the following steps for the correct procedure.


# Navigation commands
In Modes A, B, and C, the left analogic stick issues navigation commands to ROSI, comprising moving forwards/backwards and turning around its vertical axis.

![f3](https://github.com/ITVRoC/rosi_modules/blob/main/wiki/figs/f3.png)


# Flippers manual command

Mode A allows commanding each flipper independently or a combination of flippers. 
Each flipper is numerated from #1 to #4. First, press and hold the button corresponding to the flipper(s) you want to command. Then, use the vertical axis of the right analogic stick to command this(those) flipper(s) towards the ground, or to lift from the ground.

![f4](https://github.com/ITVRoC/rosi_modules/blob/main/wiki/figs/f4.png)



# Chassis commands

In Modes B and C, it is possible to issue linear and angular commands directly to the chassis frame:

![f5](https://github.com/ITVRoC/rosi_modules/blob/main/wiki/figs/f5.png)

**Note:** For modes B and C to work properly, they should be activated **ONLY** when flippers are in the configuration as depicted in the following figure:

![f6](https://github.com/ITVRoC/rosi_modules/blob/main/wiki/figs/f6.png)


You may use the Mode A to define the correct angular position for each flipper prior activating Moded B or C.





