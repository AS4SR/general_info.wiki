Gazebo is a dynamic (3D) simulator that was developed to work with ROS. There are several quadcopter models that work in Gazebo and are controllable via ROS messaging.

Install an Ubuntu bash shell to your computer:
==============================================

If you've got Mac OSX, some pre-Win10 version of Windows, or otherwise want to make ROS work on Windows 10...
-------------------------------------------------------------------------------------------------------------
1. [Install VirtualBox](https://www.virtualbox.org/wiki/Downloads)
1. [Download the Ubuntu 16.04 desktop ISO](https://www.ubuntu.com/download/desktop)
1. Install Ubuntu 16.04 as a Virtual Machine under VirtualBox. (Instructions: [link](http://www.wikihow.com/Install-Ubuntu-on-VirtualBox). Recommended CPU cores = 2-4, recommended memory = 4GB-8GB, recommended disk size = 20GB-40GB.)
1. Start up the Ubuntu 16.04 VM under VirtualBox

If you've got a flavor of Linux on your computer already, or you're an adventurous Win/Mac user...
--------------------------------------------------------------------------------------------------
1. [Download the Ubuntu 16.04 desktop ISO](https://www.ubuntu.com/download/desktop)
1. Set up Ubuntu to run dual-boot on your computer. (See: [link](https://www.tecmint.com/install-ubuntu-16-04-alongside-with-windows-10-or-8-in-dual-boot/) or [link](https://help.ubuntu.com/community/WindowsDualBoot) from Windows, [link](https://help.ubuntu.com/community/MactelSupportTeam/AppleIntelInstallation#Dual-Boot:_Mac_OSX_and_Ubuntu) from Mac OSX, [link](https://askubuntu.com/questions/474345/how-can-i-install-ubuntu-alongside-fedora) from another flavor of Linux.)

Once you have an Ubuntu bash interface (of whatever type)...
============================================================
1. Install ROS kinetic and gazebo. Instructions are [here](http://wiki.ros.org/kinetic/Installation/Ubuntu)
    1. (Note: if you install `ros-kinetic-desktop-full`, you get Gazebo along with it.)
1. Set up your catkin workspace. Instructions are [here](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment)

From here, you can start playing with ROS and Gazebo and get different models flying around in the sim.

Note for Windows 10 machines (*only if you don't care about ROS working!*)...
---------------------------------------------------------------------
Probably the easiest way to get Ubuntu 16.04 on your system is to:
1. Update Windows to the Creators Update
2. [Install Bash on Ubuntu on Windows](https://msdn.microsoft.com/en-us/commandline/wsl/install_guide)
3. [Install XMing](https://sourceforge.net/projects/xming/)

Then:
1. Run XMing
1. Run Bash on Ubuntu on Windows
1. Run at the Bash on Ubuntu on Windows commandline:

       echo "export DISPLAY=:0" >> ~/.bashrc
       source ~/.bashrc
       sudo apt update & sudo apt install gedit

***However, ROS does NOT currently work under the "Bash on Ubuntu on Windows" Windows Subsystem for Linux. To install a working version of ROS, you will need to install VirtualBox (see above).***

Further stuff:
==============

Robot packages:
---------------
For quadcopters, the ROS package [hector_quadrotor](https://github.com/tu-darmstadt-ros-pkg/hector_quadrotor/tree/kinetic-devel) has a `kinetic-devel` branch that you can 'git clone' to your catkin workspace (`~/catkin_ws`).

Note that there is currently no [latest stable package release](http://wiki.ros.org/hector_quadrotor) under kinetic (just the `kinetic-devel` branch). You need to do a "manual" install (rather than `sudo apt install ros-kinetic-hector-quadrotor` or similar -- see below).

***<u>Note that this procedure only works for Ubuntu 16.04 LTS with ROS kinetic.</u> This does <u>not</u> work under "Bash on Ubuntu on Windows" for Windows 10, due to issues with ros_comm! (See [link](https://github.com/Microsoft/BashOnWindows/issues/1391) and [link](http://answers.ros.org/question/238646/installing-ros-on-ubuntu-bash-in-windows-10/) for more information. As of 2017-05-17 and the Windows Creators Update version of the Windows Subsystem for Linux (WSL), you may be able to install and compile under bash on Win10, but if you try running `roslaunch hector_quadrotor_demo indoor_slam_gazebo.launch`, because of the `ros_comm` TCP/IP stack issues, the `controller_manager` will 'warn' that it isn't able to load the controllers, and none of the services necessary to control the UAV are loaded (e.g., `rosservice list` does now show `/enablemotors` or any of the `/controller_manager/*` services, (an example of what you should see is here: [link](http://answers.ros.org/question/214712/gazebo-controller-spawner-warning/?answer=214731#post-id-214731)).)***

Under the assumption that your catkin workspace is `~/catkin_ws`, you have three choices of installation method:
* Install manually using git:
    ```
    sudo apt install ros-kinetic-joystick-drivers ros-kinetic-teleop-twist-keyboard
    cd ~/catkin_ws/src
    git clone https://github.com/AS4SR/hector_quadrotor.git # forked from kinetic-devel branch of https://github.com/tu-darmstadt-ros-pkg/hector_quadrotor.git
    git clone -b catkin https://github.com/tu-darmstadt-ros-pkg/hector_slam.git
    git clone -b catkin https://github.com/tu-darmstadt-ros-pkg/hector_localization.git
    git clone -b kinetic-devel https://github.com/tu-darmstadt-ros-pkg/hector_gazebo.git
    git clone -b kinetic-devel https://github.com/tu-darmstadt-ros-pkg/hector_models.git
    cd ~/catkin_ws
    catkin_make
    source devel/setup.bash
    ```
**OR**
* Install using wstool:
    ```
    sudo apt install ros-kinetic-joystick-drivers ros-kinetic-teleop-twist-keyboard
    sudo apt install python-wstool ros-kinetic-geographic-msgs
    cd ~/catkin_ws
    wstool init src https://raw.githubusercontent.com/AS4SR/hector_quadrotor/kinetic-devel/tutorials.rosinstall
    catkin_make
    source devel/setup.bash
    ```
**OR**
* Install using rosinstall:
    ```
    sudo apt install ros-kinetic-joystick-drivers ros-kinetic-teleop-twist-keyboard
    rosinstall ~/catkin_ws/src /opt/ros/kinetic https://raw.githubusercontent.com/AS4SR/hector_quadrotor/kinetic-devel/tutorials.rosinstall
    cd ~/catkin_ws
    catkin_make
    source devel/setup.bash
    ```

These libraries may be needed as well:
```
sudo apt install ros-kinetic-hector-pose-estimation ros-kinetic-hector-gazebo-plugins ros-kinetic-hector-gazebo-worlds ros-kinetic-hector-sensors-description
sudo apt install ros-kinetic-gazebo-ros-control # also installs ros-kinetic-ros-control, for controller_manager and controller_interface
sudo apt install ros-kinetic-rqt-controller-interface

sudo apt install ros-kinetic-ros-controllers ros-kinetic-robot-controllers ros-kinetic-effort-controllers ros-kinetic-joint-state-controller ros-kinetic-joint-trajectory-controller # grabbing more default controllers...
sudo apt install ros-kinetic-yocs-controllers ros-kinetic-yocs-diff-drive-pose-controller ros-kinetic-yocs-safety-controller ros-kinetic-moveit-ros-control-interface ros-kinetic-moveit-sim-controller ros-kinetic-moveit-fake-controller-manager ros-kinetic-moveit-controller-manager-example # grabbing more controllers...

sudo apt ros-kinetic-hector-components-description ros-kinetic-hector-imu-tools ros-kinetic-hector-object-tracker ros-kinetic-hector-sensors-gazebo ros-kinetic-hector-worldmodel #random hector pkgs
```

To run:
* In terminal #1:
    ```
    roslaunch hector_quadrotor_demo indoor_slam_gazebo.launch
    ```
* In terminal #2: ([link](http://answers.ros.org/question/217686/controlling-hector-quadrotor-with-keyboard/))
    ```
    rosservice call /enablemotors true # so the "motors" will respond to `geometry_msgs/Twist` commands to `/cmd_vel`
    rosrun teleop_twist_keyboard teleop_twist_keyboard.py
    ```
(An alternative to `teleop_twist_keyboard` is [lharikrishnan1993/hector_keyboard_teleop](https://github.com/lharikrishnan1993/hector_keyboard_teleop), noted at the ROS wiki site ([link](http://wiki.ros.org/hector_quadrotor_teleop)).)

ROS Tutorials and Gazebo Tutorials:
-----------------------------------
* http://wiki.ros.org/ROS/Tutorials
* http://gazebosim.org/tutorials?tut=ros_overview
* http://gazebosim.org/tutorials?cat=guided_b&tut=guided_b2