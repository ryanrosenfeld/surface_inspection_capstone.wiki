**Jackal info**
* star2 ip: 192.168.8.128
* hacms IP: 192.168.15.4
* ssh: administrator@192.168.15.4
* password: clearpath


**Changing network of jackal**
1. ssh into jackel
2. wicd-curses
3. right arrow on network name, enter on connect by default, fn+f10 to return to main menu


**Surface Classification environment setup**: 
This is to ensure that whatever packages need to be installed are kept in an isolated environment
1. make a virtual environment on the jackal
2. source the virtual environment
3. use the requirements.txt file in this repo to download all packages with pip


**Jackal virtual environment info**
* environment name: surface_inspection_environment
* activating the environment: $source surface_inspection_environment/bin/activate
* exiting the environment: $deactivate

**Star network information:**
* 192.168.8.1
* username: STAR
* password: RiceLab028

**Turn on lidar node**
* roslaunch ust_10lx urg_node.launch

**Turn on camera node**
* roslaunch openni2_launch openni2.launch

**Killing normal teleoperation**
* rosnode kill → lists active nodes	
* one to kill:
     * /bluetooth_teleop/teleop_twist_joy