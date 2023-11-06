# Assumptions

- We consider two computers in the loop, named the `ROSI computer`, which is located within the robot, and the `base computer`, which is used by the user to command the robot.
- In the ROSI computer, you should have properly installed the `can` driver, and the ROS packages `rosi_core`, `ros_kortex` and `rosi_modules`. All codes have been tested in ROS Noetic.


# Bringing up

1. Insert the batteries in ROSI and turn off the emergency button. The systems should energize and boot up now.


2. Connect the Base computer to the Wi-Fi created by the ROSI robot
```
ssid: rosi
pwd: rosi1010
```
The ROSI computer should be configured in this network as `192.168.1.2`. You should manually set the base computer to the IP `192.168.1.XX`. We recommend to set `XX` between `30` and `40`.


3. Connect to the ROSI computer terminal via `ssh`. In the base computer, do
```
$ ssh rosi@192.168.1.2
```
You should login with the user:
```
usr: rosi
pwd: rosi
```

**Note:** We recommend to register the ROSI IP on the `/etc/hosts/` file to facilitate this step. 


4. Bring up the `can` network on the ROSI computer:
```
sudo ip link set down can0
sudo ip link set can0 type can bitrate 500000
sudo ip link set up can0
sudo ifconfig can0 txqueuelen 75
```

**Note:** If not already set, we recommend to create a `.sh` file, populate it with the code abovementioned, and configure it to run automatically on the boot-up of the ROSI computer.


5. On the ROSI computer, open a terminal and run the core nodes
```
$ roslaunch rosi_bringup core.launch
```

6. Still in the ROSI computer, 



