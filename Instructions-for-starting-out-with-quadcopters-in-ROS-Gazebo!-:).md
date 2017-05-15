Gazebo is a dynamic (3D) simulator that was developed to work with ROS. There are several quadcopter models that work in Gazebo and are controllable via ROS messaging.

Install an Ubuntu bash shell to your computer:
==============================================

If you have a Windows 10 machine...
-----------------------------------
Probably the easiest way to get Ubuntu 16.04 on your system is to:
1. Update Windows to the Creators Update
2. [Install Bash on Ubuntu on Windows](https://msdn.microsoft.com/en-us/commandline/wsl/install_guide)
3. [Install XMing](https://sourceforge.net/projects/xming/)

Then:
1. Run XMing
1. Run Bash on Ubuntu on Windows
1. Run at the Bash on Ubuntu on Windows commandline:

       echo "export DISPLAY=:0" >> ~/.bashrc
       sudo apt update & sudo apt install gedit

If you've got Mac OSX or some other version of Windows...
---------------------------------------------------------
1. [Install VirtualBox](https://www.virtualbox.org/wiki/Downloads)
1. [Download the Ubuntu 16.04 desktop ISO](https://www.ubuntu.com/download/desktop)
1. Install Ubuntu 16.04 as a Virtual Machine under VirtualBox.
1. Start up the Ubuntu 16.04 VM under VirtualBox

If you've got a flavor of Linux on your computer already...
-----------------------------------------------------------
1. [Download the Ubuntu 16.04 desktop ISO](https://www.ubuntu.com/download/desktop)
1. Set up Ubuntu to run dual-boot on your computer

Once you have an Ubuntu bash interface (of whatever type)...
============================================================
1. Install ROS kinetic and gazebo. Instructions are [here](http://wiki.ros.org/kinetic/Installation/Ubuntu)
    1. (Note: if you install `ros-kinetic-desktop-full`, you get Gazebo along with it.)
1. Set up your catkin workspace. Instructions are [here](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment)

From here, you can start playing with ROS and Gazebo and get different models flying around in the sim.

Further stuff:
==============

Robot packages:
---------------
For quadcopters, the ROS package [hector_quadrotor](https://github.com/tu-darmstadt-ros-pkg/hector_quadrotor/tree/kinetic-devel) has a `kinetic-devel` branch that you can 'git clone' to your catkin workspace (`~/catkin_ws`).
```
cd ~/catkin_ws/src
git clone -b kinetic-devel https://github.com/tu-darmstadt-ros-pkg/hector_quadrotor.git
```
Or you can get the [latest stable package release](http://wiki.ros.org/hector_quadrotor) for kinetic instead:
```
sudo apt update
sudo apt install ros-kinetic-hector-quadrotor
```

ROS Tutorials and Gazebo Tutorials:
-----------------------------------
* http://wiki.ros.org/ROS/Tutorials
* http://gazebosim.org/tutorials?tut=ros_overview
* http://gazebosim.org/tutorials?cat=guided_b&tut=guided_b2