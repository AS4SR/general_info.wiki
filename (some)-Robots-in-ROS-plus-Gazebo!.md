Master list provided at ROS wiki site: <http://wiki.ros.org/Robots>

---
---
## Used in current projects:

### -- Rover systems --

#### Turtlebot:
* [Landing page](http://learn.turtlebot.com/) for turtlebot tutorials and [package installation instructions](http://wiki.ros.org/turtlebot/Tutorials/indigo/Turtlebot%20Installation) for ROS indigo + gazebo (e.g., [turtlebot_simulator](http://wiki.ros.org/turtlebot_simulator))
    * [gazebo + rviz tutorial](http://learn.turtlebot.com/2015/02/03/3/>) for ROS indigo
        * for Kinect driver installation on Turtlebot netbook, see also: [link](http://learn.turtlebot.com/2015/02/01/5/)
* [ROS wiki page](http://wiki.ros.org/Robots/TurtleBot) with more straightforward turtlebot tutorials

---
### -- Manipulator systems --

#### WidowX arm:
* [RobotnikAutomation/widowx_arm](https://github.com/RobotnikAutomation/widowx_arm) -- official ROS packages
    * for an example of gazebo integration, see the ["CRUMBproject/ROS"](https://github.com/CRUMBproject/ROS) page on the combined turtlebot+WidowX system, as-given below

#### Inmoov dual-manipulator system:
* [MatthewVerbryke/inmoov_ros](https://github.com/MatthewVerbryke/inmoov_ros) -- amalgam of two other Inmoov repositories, being written to include a working Inmoov model in gazebo7 + ROS kinetic with the 'correct' hands

---
### -- Combined systems --

#### UAV + small balsa-wood manipulator arm: 
* ((in-progress))
* UAV = DJI Flame Wheel (suggested by Brian)
    * available at UAV Master Lab
    * <https://www.dji.com/flame-wheel-arf> -- no known gazebo model for UAV
* tutorials on creating gazebo(/sdf) files for a combined system
    * create a simple gripper: [link](http://gazebosim.org/tutorials/?tut=simple_gripper)
    * combine the two separate robotic systems: [link](http://gazebosim.org/tutorials?tut=attach_gripper)

#### Gazebo model files for Aerial Manipulator (work still in-progress):
* [medhijk/Aerial-Manipulator](https://github.com/medhijk/Aerial-Manipulator) -- integration of simple gripper arm with [hector_quadrotor](https://github.com/tu-darmstadt-ros-pkg/hector_quadrotor/tree/kinetic-devel) on gazebo 7, sdf and config files


---
---
## For reference:

### -- Rover systems --

#### Pioneer 3-DX:
* [cmcghan/PioneerModel](https://github.com/cmcghan/PioneerModel) -- updated for {ROS indigo + gazebo 2, ROS jade + gazebo 5}, uses the ROSARIA interface
* [original model](https://github.com/MobileRobots/amr-ros-config) from Adept MobileRobots and the [ROS website](http://wiki.ros.org/Robots/AMR_Pioneer_Compatible) discussing the different available controllers/interfaces

---
### -- Manipulator systems --

#### Robonaut2:
* [ROS wiki page](http://wiki.ros.org/Robots/Robonaut2) and [installation+runtime instructions](https://gitlab.com/nasa-jsc-robotics/robonaut2/wikis/R2%20Gazebo%20Simulation) for ROS indigo + gazebo5

#### DRC (DARPA Grand Robotics Challenge) setup:
* [Bitbucket landing page](https://bitbucket.org/osrf/drcsim) and [wiki page](https://bitbucket.org/osrf/drcsim/wiki/Home)
 * [Gazebo-DRCSim tutorial listing](http://gazebosim.org/tutorials?cat=drcsim) and [installation page](http://gazebosim.org/tutorials?tut=drcsim_install&cat=drcsim)

##### Robots related to the DRC (random-ish listing):
* Walk-Man paper, with links to gitlab repositories: [link](http://journal.frontiersin.org/article/10.3389/frobt.2016.00025/full)
* Team ViGIR github repositories, including FlexBE behavior engine: [link](https://github.com/team-vigir)

---
### -- Underwater vehicles --

#### UWSim + freefloating_gazebo(_demo):
* UWSim:
 * [ROS wiki page](http://wiki.ros.org/uwsim) and [installation instructions](http://www.irs.uji.es/uwsim/wiki/index.php?title=Installing_UWSim) for the UWSim package
 * <http://www.irs.uji.es/uwsim/> -- main website for the project
* free_floating_gazebo:
 * [freefloating-gazebo/freefloating_gazebo](https://github.com/freefloating-gazebo/freefloating_gazebo) -- base packages for gazebo plugins for UWSim
 * [freefloating-gazebo/freefloating_gazebo_demo](https://github.com/freefloating-gazebo/freefloating_gazebo_demo) -- demo package that includes example AUV glider model with manipulator arm + controller interface

---
### -- Unmanned Air Vehicles (UAVs) --

#### Parrot Drones:
* [ROS wiki page (ardrone_autonomy)](http://wiki.ros.org/ardrone_autonomy) for Parrot AR-Drone 1.0 and 2.0
    * [ROS wiki page for tum_simulator](http://wiki.ros.org/tum_simulator) -- gives gazebo functionality, based on the work done by [these folks](http://wiki.ros.org/tu-darmstadt-ros-pkg/
        * original [tum-vision](https://github.com/tum-vision/tum_simulator) for ROS hydro
        * newer [dougvk](https://github.com/dougvk/tum_simulator) for ROS indigo
        * ...but note that each is old, has been forked and modded since -- see: [tum-vision graph](https://github.com/tum-vision/tum_simulator/network) and [dougvk graph](https://github.com/dougvk/tum_simulator/network))
            * [thinclab/thinc_simulator](https://github.com/thinclab/thinc_simulator) -- tum-vision fork for multiple drones
            * [hoangtungdinh](https://github.com/hoangtungdinh/tum_simulator) or [pandora-auth-ros-pkg](https://github.com/pandora-auth-ros-pkg/tum_simulator) -- dougvk forks that claim to have more realistic dynamics
* [ROS wiki page (bebop_autonomy)](http://wiki.ros.org/bebop_autonomy) for Parrot Bebop drone
    * [ayushgaud/rotors_simulator](https://github.com/ayushgaud/rotors_simulator) -- gazebo model for the Parrot Bebop drone (that uses the ETH RotorS package)
        * found through a [short](http://answers.ros.org/question/238596/is-there-a-ros-simulation-for-parrot-bebop-drone-2-using-bebop_autonomy/) but [circuitous](https://github.com/AutonomyLab/bebop_autonomy/issues/60) [route](http://stackoverflow.com/questions/41326090/how-to-fly-a-parrot-bebop-drone-in-tum-simulator/41365756#41365756)

---
### -- Combined systems --

#### Turtlebot + WidowX arm
* [CRUMBproject/ROS](https://github.com/CRUMBproject/ROS) -- see also the University of Málaga's [project website](http://babel.isa.uma.es/crumb/index.php/category/work/ros-simulator/) for the combined system

---
---

## ROS+gazebo model, normal issues:

### Issues with "exploding robots":

These are usually/generally caused by one or more of the following:
* a too-large JointVelocityController derivative gain in the PID controller (fix by making it smaller)
* PID values in general are too big (fix by making them smaller)
* inertia values of the robot too small (fix by making them bigger)

It could also be problems with the setup of the \<collision\> tag (overlaps in collision objects between two or more joints, etc.), or the joint limits (e.g., you start a joint at a default joint angle that's outside the limits).

If fixing the above doesn't solve the issue...
* it may be "typical numerical instability of the current constraint solver. The redundant contacts of the cylinder/box with the ground has made the system stiff enough that your solution [j]itters/fails to converge."
* recommended solutions are:
    * "switch to single contact (e.g. use spheres, trimeshes, etc) or shorten the moment arm between the two contacts on the same [geometric object] with the ground, [e.g.]... shorten your [geometric object] so the length is say 0.05m instead of 0.145m, your simulation will be stable"
    * "reduce mass ratio between the base and the [e.g.] wheels...  heavy objects sitting on top of light objects produces an ill conditioned system for ode formulation"
    * "lower `<stepTime>`, increase `<quickStepIters>` or decrease `<quickStepW>` ... [for a stable but] slower simulation" (see: [link](http://gazebosim.org/tutorials?tut=modifying_world), [link](http://gazebosim.org/tutorials?tut=preset_manager&cat=physics), and [link](http://sdformat.org/spec?elem=physics))
    * "increase the [object's] inertia"
        * "A[n] inertia matrix [with] diagonal terms that [are] lower than mass / 1000.0 makes the item unstable (w/ ground at least). Using standard inertia matrix for cubes, cylinders or spheres works good enough." (see: [link](https://github.com/awesomebytes/gazebo_tests))
        * Steps to fix:
            * If there are any diagonal inertia values (ixx iyy izz) in the object that are less than 0.001, change them to 0.001 (or higher)
            * Back-calculate from the new/revised inertia matrix what the mass should be for the object
            * Update the mass for the object (but keep the center of mass the same)
        * See also: [explanation of inertia matrix](http://answers.gazebosim.org/question/4372/the-inertia-matrix-explained/), and [tutorial for computing the mass, center of mass, and inertia matrix for a part from mesh files](http://gazebosim.org/tutorials?tut=inertia&cat=build_robot)

References: [link](http://answers.gazebosim.org/question/4102/my-robot-blows-up-when-i-launch-the-controllers-update-2/), [link](http://ros-users.122217.n3.nabble.com/gazebo-robot-model-dances-td1601337.html)

---
---

## Other useful resources:

### Tutorials:

* URDF model tutorial for Gazebo: [link](http://gazebosim.org/tutorials/?tut=ros_urdf)
* Contact sensor tutorial for Gazebo: [link](http://gazebosim.org/tutorials?tut=contact_sensor)
* Adding Physical and Collision Properties to a URDF Model tutorial: [link](http://wiki.ros.org/urdf/Tutorials/Adding%20Physical%20and%20Collision%20Properties%20to%20a%20URDF%20Model)
* Friction tutorial for Gazebo: [link](http://gazebosim.org/tutorials?tut=friction)

### Definitions of interesting problems:

* Exploration problem (information theory): [Wikipedia page](https://en.wikipedia.org/wiki/Exploration_problem)
* Decision theory (CS/AI-related): [Wikipedia page](https://en.wikipedia.org/wiki/Decision_theory)

### Used by Prof. Kelly Cohen's students in the UAV M.A.S.T.E.R. Lab:

* mavros: [ROS Wiki page](http://wiki.ros.org/mavros)
* hector_quadrotor: [ROS Wiki page](http://wiki.ros.org/hector_quadrotor) and [github page](https://github.com/tu-darmstadt-ros-pkg/hector_quadrotor/tree/kinetic-devel)
    * keyboard control: [example](http://answers.ros.org/question/217686/controlling-hector-quadrotor-with-keyboard/)
    * remember to enable the motors first before you start trying to send `geometry_msgs/Twist` commands to `/cmd_vel` via:
```
$ cd ~/catkin_ws
$ source devel/setup.bash
$ rosservice call /enable_motors true
```

### Used by Robotics Team @UC:

* move_base: [ROS Wiki page](http://wiki.ros.org/move_base)
* ...

### Dual-arm manipulation info:

* Dual-arm manipulation - a survey: [paper link](http://www.sciencedirect.com/science/article/pii/S092188901200108X)
* Theory and Implementation of Dual-Arm Manipulation Planning: [paper link, direct to pdf](http://people.csail.mit.edu/jingjin/ICRA15/A-10.pdf)
* Google search, `dual arm manipulation`: [link](https://www.google.com/search?q=dual+arm+manipulation&oq=dual+arm+manipulation&aqs=chrome..69i57.2754j0j7&sourceid=chrome&ie=UTF-8)

### Other random interesting-looking stuff from elsewhere that may or may not be useful to look into...:

* Dronecode/sitl_gazebo flight simulator: [github page](https://github.com/Dronecode/sitl_gazebo)
* Johns Hopkins University ASCO Lab: [robots](https://asco.lcsr.jhu.edu/robots/)
* jack-ui: [github page](https://github.com/sonyccd/jack-ui)
* The Construct Sim: [webpage](http://sw.theconstructsim.com/login/?next=/)

### VR-related:

* MohitShridhar/oculus_gazebo_navigator: [github page](https://github.com/MohitShridhar/oculus_gazebo_navigator) and [Installation and Setup](https://github.com/MohitShridhar/oculus_gazebo_navigator/wiki/1.-Installation-&-Setup)
* indoor localization using HTC Vive: [news article](http://www.ros.org/news/2016/08/03mm-indoor-localization-with-ros-and-htc-vive.html) and [github page](https://github.com/robosavvy/vive_ros)
* short discussion on current VR devices supported by ROS/Gazebo: [link](https://www.quora.com/What-is-the-latest-VR-device-which-supports-ROS)
* oculus_rviz_plugins: [github network diagram](https://github.com/OSUrobotics/oculus_rviz_plugins/network) and [OSUrobotics github repo](https://github.com/OSUrobotics/oculus_rviz_plugins), FAQ says support is for Oculus DK2 ([link](https://github.com/OSUrobotics/oculus_rviz_plugins/wiki/FAQ))