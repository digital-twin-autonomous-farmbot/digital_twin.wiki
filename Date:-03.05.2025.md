
## Subject: Building a Digital Twin and Integration of ros2_control, nav2, and slam_toolbox using ROS 2 Jazzy

### 1. Objective:

The goal was to create a functional simulation environment (Digital Twin) of the robot and to integrate the following ROS 2 packages:

* ros2_control

* nav2

* slam_toolbox

### 2. Approach & Issues:

Initial Attempt to Build a Custom Digital Twin (Unsuccessful):

* The initial approach involved developing a Digital Twin based on the [pw2 project](https://github.com/digital-twin-autonomous-farmbot/digital_twin)

* All wheels were initially defined as continuous joints.

* Later, to simulate a robot driven by a single motor (as in the physical prototype), all wheels were redefined as fixed joints.

* Additionally, a virtual continuous joint was added to represent the robot's motion axis.

* Outcome: While the model could be successfully launched in Gazebo and RViz2, the integration of ros2_control and nav2 did not work.

* Errors included:

* Crash of ros2_control_node (Exit Code -6)

* Configuration mismatch with diff_drive_controller

* URDF inconsistency (fixed wheels not supported by the controller)

* Pose-related issues and disconnected vertices in the simulated environment

### 3. Research & Successful Integration:

Adoption of an Existing Reference Project:
* To overcome these issues, a working example project was found and analyzed:

* [minibot](https://github.com/digital-twin-autonomous-farmbot/minibot.git)

* This project demonstrated full integration of ros2_control, nav2, and slam_toolbox.

* The Digital Twin from the repository worked and responded correctly to control inputs.

* The entire codebase from this repository was adopted and thoroughly customized to match the specifications of the current project:

> * Physical dimensions of the robot

> * Use of the GoPiGo3 head

> * Integration of the RPLidar A2

* This adaptation marked the first successful implementation of a functioning Digital Twin for the project.

### 4. Lidar Integration:

* The RPLidar A2 M12 was successfully integrated using the official ROS 2 repository:
* [rplidar_ros](https://github.com/Slamtec/rplidar_ros.git (using the ros2 branch)).

* The package was built using colcon build and tested successfully.

### 5. Custom ROS 2 Node Development:

* GoPiGo3 ROS 2 Node (Not Yet Functional):
* Since the current hardware prototype uses a GoPiGo3 head (rather than an ESP32 and Cytron MDD3A), a custom ROS 2 node was developed.

* This node uses the easygopigo3 Python library and is designed to listen to cmd_vel messages and control the motors accordingly.

* Current status:
* The node has been written and tested in isolation, but does not yet run properly on the Raspberry Pi.

### GoPiGo3 Library Installation on Ubuntu

**Status:** Problem unresolved — paused for reevaluation.

**Attempts Summary:**

* Ran official update_gopigo.sh installer — failed due to pi user dependency and deprecated Python packaging.

* Manually installed GoPiGo3 Python library — encountered missing I2C_mutex module (original repository unavailable).

* Attempted legacy fixes:

* Installed I2C_mutex from archived RFR_Tools commit.

* Created minimal placeholder for I2C_mutex.py.

* Tested virtualenv isolation — unresolved dependency chain issues.

* Explored direct I2C control via smbus2 as temporary workaround.

**Key Obstacles:**

* DexterInd’s scripts assume Raspberry Pi OS (pi user, specific paths).

* Critical dependencies (I2C_mutex) no longer maintained in expected repositories.

**Next Steps (After Break):**

Reassess whether to:

* Pursue deeper legacy dependency resolution.

* Fully transition to direct I2C/SMBus control.

* Switch to alternative motor controller libraries.

