Welcome to the mobi_head_gazebo_moveit wiki!

Here we provide instructions to run the Gazebo simulation of Tablet Head Robot.

Pre-requisites:
1. Install ROS-Melodic by following instructions from here: http://wiki.ros.org/melodic/Installation/Ubuntu
2. Install MoveIt by following instructions from here: https://moveit.ros.org/install/

First, create a new catkin workspace and clone the github repository:

`mkdir -p ~/catkin_ws_mobi_head/src`

`cd ~/catkin_ws_modi_head/src`

`git clone https://github.com/alapkshirsagar/mobi_head_gazebo_moveit.git`

Also add the "dynamixel_motor" package in the src folder.

`git clone https://github.com/arebgun/dynamixel_motor.git`

Build the catkin_ws

`cd ~/catkin_ws_mobi_head`

`catkin_make`

`source devel/setup.bash`

We provide a launch file mobi_head_gazebo_moveit.launch in the mobi_head_gazebo package to start all the required nodes. You can launch this file with this command:

`roslaunch mobi_head_gazebo mobi_head_gazebo_moveit.launch`

You should see two windows pop-up, one with the Tablet Head Robot model in Gazebo and the other Rviz MoveIt plugin.



You can check MoveIt and Gazebo connection by planning a motion. To do this, go to 'Planning' tab in the Rviz plugin and select '<random valid>' under the 'Select Goal State' Query. Then click on 'Update' followed by 'Plan and Execute'. This will generate a motion plan from robot's start pose to the end pose and the motion plan will be executed by the Gazebo model.
 
### MoveIt RobotCommander
You can control the Tablet head robot using MoveIt. Tutorial: http://docs.ros.org/melodic/api/moveit_tutorials/html/doc/pr2_tutorials/planning/scripts/doc/move_group_python_interface_tutorial.html

