# Table of Contents
- [Requirements](#requirements)
  * [Arm support](#arm-support)
- [About the simulator](#about-the-simulator)
  * [Assumptions](#assumptions)
  * [Configuration](#configuration)
- [Setup](#setup)
  * [Grab the hector_gazebo packages](#grab-the-forked-hector_gazebo-packages)
  * [Grab the hlpr_simulation packages](#grab-the-hlpr_simulation-packages)
- [Startup](#startup)

# Requirements

- Ubuntu 14.04 Trusty (this is the only distro we've tested on so far)
- ROS [Indigo](http://wiki.ros.org/indigo)
- Stanley Vector [Repo](https://github.com/StanleyInnovation/vector_v1)
- Gazebo 2 (included in ROS Indigo)

## Arm support
If you want to have support to control the arm - you will need the HLP-R manipulation stack. Setup and instructions can be found in the [hlpr_manipulation](https://github.com/HLP-R/hlpr_manipulation) repo.

# About the simulator
Currently we are using Gazebo 2 - the default Gazebo version that comes with Indigo. There are some plans to upgrade this to Gazebo 7, but currently it is not supported.
Additionally, we use a Gazebo plug-in to simulate robot motion that does not support holonomic robots. Until this is resolved, we use a fork of this plug-in with patches applied.

## Assumptions
The simulator currently makes some assumptions about the platform.
- The [Kinova](http://www.kinovarobotics.com/assistive-robotics/products/manipulation/) Jaco2 Arm has velocity, position, and torque based control. The simulator supports only position based control. This is due to Gazebo being poor at setting joint velocities to 0. In velocity control the arm tends to drift. Future plans will add this ability, but for now only position trajectories can be sent.
- We communicate to the simulator robot through a conversion script that takes commands sent to the real robot topics and sends them to simulated topics. Unfortunately, the real robot uses low-level Kinova controllers for cartesian velocity control of the arm. To simulate this we use MoveIt! and a simple position estimation given a specific velocity. Future editions of this script will remove dependencies to MoveIt!
- To launch the teleop script, it is the same command that is run on the real robot:
  - `roslaunch vector_remote_telop vector_remote_teleop.launch`

## Configuration
The simulator has several flags that can toggle different functionality depending on what you want to be running at default launch. These flags are mostly identical to the ones in the `hlpr_vector_wpi_jaco_moveit_config` package. These flags are used currently because we added Cartesian velocity teleop control to the simulator and it is linked to wpi_jaco and MoveIt!. You can find these flags in `vector_controller.launch`
By default teleop with the arm is disabled unless these flags are set. The flags are as follows: 

- `moveit_launch`: This flag determines if we launch MoveIt! at all. If this is set to false, then the following flags will not matter. MoveIt! will not be launched and teleop with the arm is disabled in simulation.
- `wpi_jaco_launch`: This flag will launch the wpi_jaco_arm launch file `arm.launch`. This is currently the main driver we're using to interface with the arm
- `use_wpi_jaco_exec`: This flag tells MoveIt! that we want to use the wpi_jaco_wrapper controllers to send commands when interfacing with MoveIt! If you do not want to send commands through MoveIt! then this can be sent to false. **Warning** You cannot set this to true and set `wpi_jaco_launch` to false. MoveIt! will look for the wpi_jaco_wrapper driver and will crash because it cannot find it

# Setup
This assumes you are continuing from the installation from the Stanley wiki.


## Grab the forked hector_gazebo packages
1. Clone the hector_gazebo fork in the HLP-R repository
2. Add hector_gazebo package to your catkin workspace
  - `ln -s ~/Software/HLP-R/hector_gazebo/ ~/vector_ws/src/`

## Grab the hlpr_simulation packages
1. Clone the hlpr_simulation package
  - We suggest putting it in a `~/Software/HLP-R/` folder
2. Add hlpr_simulation package to your catkin workspace
  - `ln -s ~/Software/HLP-R/hlpr_simulator/ ~/vector_ws/src/`
3. Run `catkin_make` on your workspace

# Startup 
Simply launch the whole pipeline (make sure your flags are set correctly in `vector_controller.launch`)
  - `roslaunch hlpr_gazebo vector.launch`

You should see the robot in a small room with a desk. There should be a small box on the desk. If the box is not there, you might have to respawn the box

- Delete the bean_box from the scene using the gazebo interface
- `roslaunch hlpr_gazebo spawn_box.launch`

The robot should be in a starting pose for the arm with the linear actuator at 0.5 meters. Note: to change the default values, you can look at the `vector_controller.launch` file in `hlpr_gazebo/launch`