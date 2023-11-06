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
- MODE A - Flippers in manual mode. 
- MODE B - Chassis in manual mode.
- MODE C - Chassis attitude controller.
- MODE D - Controlling the embedded 










