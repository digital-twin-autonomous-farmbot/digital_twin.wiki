# Date: 12.04.2025
The barshrc file has been modified. The following source commands have been removed or commented out:

```bash
source /opt/ros/rolling/setup.bash
export GZ_CONFIG_PATH=/usr/share/gz
export GAZEBO_PLUGIN_PATH=$GAZEBO_PLUGIN_PATH:/opt/ros/rolling/lib
export LB_LIBARY_PATH=$LD_LIBRARY_PATH:/opt/ros/rolling/lib
```
**Reason**: Switched to ros2 jazzy

Had to undo this because the packages were not installed correctly after a build command. 

### ros2_control and ros2_controller 
While developing my digital twin project using ROS 2 Jazzy on Ubuntu 24.04 (Noble Numbat), I encountered challenges with the availability and stability of [pre-built binary packages](https://control.ros.org/jazzy/doc/getting_started/getting_started.html). Although ROS 2 Jazzy is officially supported on Ubuntu 24.04, certain packages, notably ros2_control and ros2_controllers, were either missing or had [unresolved binaries](https://github.com/ros2/ros2/issues/1621?utm_source=chatgpt.com)in the binary repositories.

** ROS 2 Jazzy – Building ros2_control from Source **
I tried to install the packages form the Source, however I encountered several challenges during the source build process. Initially, I faced issues with the vcs import command, which failed due to the absence of the expected src directory. I realized that my workspace used a scr directory instead, leading to the error. Renaming scr to src resolved this particular issue.

Subsequently, running rosdep install with the --ignore-src flag resulted in errors indicating that the src path did not exist. This was due to the previous misnaming of the directory. After correcting the directory name, rosdep was able to locate and install the necessary dependencies.

After I cloned the repositories and build the working directory new, I faced a build error in ros2_control_demo_example_4, where a static assertion failed due to a std::variant type mismatch. This was likely caused by an incorrect type being used in the variant, which must contain each type exactly once. Ensuring that the variant types are correctly specified resolved this issue.

So I moved on to build the model and posponed this step.

References:

[ROS 2 Jazzy Installation Troubleshooting](https://docs.ros.org/en/jazzy/How-To-Guides/Installation-Troubleshooting.html)

[ROS 2 ros2_control GitHub Repository](https://github.com/ros-controls/ros2_control)

[ROS 2 colcon Build Documentation](https://colcon.readthedocs.io/)

## Move the model in the Rviz2 visualisator

I worked on setting up the robogardener ROS 2 package and its custom launch file robogardener.py, which should start both the robot_state_publisher and my own state_publisher node. I ran into a few problems during this process. First, there was a syntax issue in the launch file — I had incorrectly used a default argument when creating LaunchDescription, which caused it to crash. After fixing that, the launch system threw an error saying the libexec directory for robogardener didn't exist.

That was likely because my node, located at the root of the package (on the same level as the CMakeLists.txt), wasn’t being declared or installed correctly in the build system. I updated the CMakeLists.txt to properly register and install the node, but the issue still isn’t fully resolved — launching the robogardener.py file still fails due to the missing executable path.

Meanwhile, I also worked on the model package and successfully launched model_motor.launch.py after rebuilding and remembering to re-source the workspace (source install/setup.bash). That package now works as expected.

To summarize: I fixed syntax errors, adjusted the build config, and sorted out environment variable issues. The model package is working fine now, but robogardener still needs debugging to correctly find and launch the custom node.

### Last try to run the new node

I set up a setup.py file for my new node, this should have resolved the issue that the packages "robogardener" and the node "state_publisher" are not found after the working directory is rebuild. However, the problem still remains. 

### How to fix this: Options

1. Use a C++ node which allready existy -> odom

2. Split the Robogardener Package into two parts like the digital twin

3. niv2 read into how the movement in rviz2 works use niv2


