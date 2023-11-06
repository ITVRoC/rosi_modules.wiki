Welcome!

This wiki provides information on how to install and run the rosi_modules package, which provides middle-level control algorithms for ROSI.

First of all, you need to [install](https://github.com/ITVRoC/rosi_modules/wiki/Install) this package on the ROSI computer.

In the base computer, you only need the joy_node and a joystick for properly operating the robot. However, if you want to improve the code, we recommend to install `rosi_modules` also in the base computer.

After installing, you might want to [set-up](https://github.com/ITVRoC/rosi_modules/wiki/Bring%E2%80%90up-set%E2%80%90up) which nodes will be called when running this package.

Now, its time to [run](https://github.com/ITVRoC/rosi_modules/wiki/Run#assumptions) the nodes. At this point, the robot is ready to operate.

The package allows to issue velocity commands directly to the chassis frame using a [joystick](https://github.com/ITVRoC/rosi_modules/wiki/Operating-with-the-joystick), or by publishing `Twist` messages to the topic `/rosi/base/space/cmd_vel/autnav`.