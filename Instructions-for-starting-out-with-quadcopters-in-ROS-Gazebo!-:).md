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

*** IN-PROGRESS! INSTRUCTIONS NOT YET VIABLE!! ***

Robot packages:
---------------
For quadcopters, the ROS package [hector_quadrotor](https://github.com/tu-darmstadt-ros-pkg/hector_quadrotor/tree/kinetic-devel) has a `kinetic-devel` branch that you can 'git clone' to your catkin workspace (`~/catkin_ws`).
```
cd ~/catkin_ws/src
git clone -b kinetic-devel https://github.com/tu-darmstadt-ros-pkg/hector_quadrotor.git
sudo apt install ros-kinetic-hector-localization # message_to_tf
git clone -b kinetic-devel https://github.com/tu-darmstadt-ros-pkg/hector_gazebo.git
git clone -b kinetic-devel https://github.com/tu-darmstadt-ros-pkg/hector_models.git
# probably needed as well:
sudo apt install ros-kinetic-hector-pose-estimation ros-kinetic-hector-gazebo-plugins ros-kinetic-hector-gazebo-worlds ros-kinetic-hector-sensors-description
sudo apt install ros-kinetic-hector-gazebo ros-kinetic-hector-slam ros-kinetic-hector-slam ros-kinetic-hector-models # just in case...
sudo apt install ros-kinetic-gazebo-ros-control # also installs ros-kinetic-ros-control, for controller_manager and controller_interface
sudo apt install ros-kinetic-rqt-controller-interface

sudo apt install ros-kinetic-joystick-drivers # joy(?)
sudo apt install ros-kinetic-teleop-twist-keyboard # for non-joystick / keyboard-teleop instead

sudo apt install ros-kinetic-effort-controllers ros-kinetic-joint-state-controller ros-kinetic-joint-trajectory-controller # grabbing more default controllers...
sudo apt install ros-kinetic-ros-control ros-kinetic-ros-controllers
sudo apt install ros-kinetic-yocs-controllers ros-kinetic-yocs-diff-drive-pose-controller ros-kinetic-yocs-safety-controller
sudo apt install ros-kinetic-robot-controllers
sudo apt install ros-kinetic-moveit-ros-control-interface ros-kinetic-moveit-sim-controller ros-kinetic-moveit-fake-controller-manager ros-kinetic-moveit-controller-manager-example

# random hector pkgs
sudo apt ros-kinetic-hector-components-description ros-kinetic-hector-imu-tools ros-kinetic-hector-object-tracker ros-kinetic-hector-sensors-gazebo ros-kinetic-hector-worldmodel

# trying to get pr2_teleop installed, in case that helps with some dependencies...
#git clone https://github.com/pr2/pr2_apps.git
#git clone https://github.com/pr2/app_manager.git
#git clone https://github.com/pr2/pr2_mechanism.git
#git clone https://github.com/pr2/pr2_mechanism_msgs.git
#git clone https://github.com/pr2/pr2_common_actions.git
#git clone https://github.com/pr2/pr2_controllers.git
#git clone https://github.com/pr2/willow_maps.git
sudo apt install ros-kinetic-pr2-common
sudo apt install ros-kinetic-moveit-msgs


cd ~/catkin_ws
catkin_make
source devel/setup.bash
```

To run: (currently not working yet!!) (controller_manager seems to 'warn' that it isn't able to load the controllers...)
```
roslaunch hector_quadrotor 
rosrun teleop_twist_keyboard teleop_twist_keyboard.py # see: http://answers.ros.org/question/217686/controlling-hector-quadrotor-with-keyboard/
# alt. is: https://github.com/lharikrishnan1993/hector_keyboard_teleop (noted at: http://wiki.ros.org/hector_quadrotor_teleop )
```

rosinstall usage...?
```
rosinstall ~/catkin_ws/src /opt/ros/kinetic https://raw.githubusercontent.com/tu-darmstadt-ros-pkg/hector_quadrotor/kinetic-devel/hector_quadrotor.rosinstall
```

Note that there is currently no [latest stable package release](http://wiki.ros.org/hector_quadrotor) under kinetic (just the `kinetic-devel` branch).

Last working version (on Jishu's machine) (...missing steps though? issues with controller_manager???):
```
sudo apt install python-wstool
mkdir ~/hector_quadrotor_tutorial
cd ~/hector_quadrotor_tutorial
wstool init src https://raw.githubusercontent.com/medhijk/hector_quadrotor/indigo-devel/tutorials.rosinstall
sudo apt install ros-kinetic-geographic-msgs
cd ~/hector_quadrotor_tutorial
catkin_make
source devel/setup.bash
```

Also note that you need to send an "enable motors" command (`rosservice call /enablemotors true`) to the simulated motors in order for the quadrotor to respond to commands to `/cmd_vel` as a `geometry_msgs/Twist`.

ROS Tutorials and Gazebo Tutorials:
-----------------------------------
* http://wiki.ros.org/ROS/Tutorials
* http://gazebosim.org/tutorials?tut=ros_overview
* http://gazebosim.org/tutorials?cat=guided_b&tut=guided_b2