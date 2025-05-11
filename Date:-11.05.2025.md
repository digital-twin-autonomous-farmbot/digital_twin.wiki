# Test LiDAR

## Objective

Start LiDAR from within the conatiner on the raspberry pi, visualize the LiDAR date in rviz2 runing in the conatiner on the laptop. 


Run the conatinerts an both machines. 

For the Laptop:

1. `xhost +local:docker`

2. `sudo docker run -it --rm --network host --env="DISPLAY=$DISPLAY" --env="QT_X11_NO_MITSHM=1" --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" grahanoi95/minibot_image`

3. 
```bash
export ROS_DOMAIN_ID=42
export ROS_AUTOMATIC_DISCOVERY_RANGE=off
export ROS_STATIC_PEERS=<peer-IP>
```
For the Raspberry Pi: 

1. sudo docker run -it --rm --network host --device=/dev/ttyUSB0 ros:jazzy-arm64-desktop

2.
```bash
export ROS_DOMAIN_ID=42
export ROS_AUTOMATIC_DISCOVERY_RANGE=off
export ROS_STATIC_PEERS=<peer-IP>
```

### Problem

RViz launched in a Docker container on the laptop only showed map as the available Fixed Frame. Although LiDAR LaserScan messages were being received, they were being dropped with the message:
```
Message Filter dropping message: frame 'laser' ... for reason 'discarding message because the queue is full'
``` 
This indicated that RViz could not transform the incoming laser scan data to the Fixed Frame due to a missing TF transform.

### Diagnosis

* The LiDAR was publishing data in the laser frame.

* RViz was set to use map as the Fixed Frame, but no transform between map and laser was available.

* This caused all scan data to be discarded.

* RViz was running in a separate Docker container and did not receive any dynamic TF data from the Raspberry Pi container due to limited ROS 2 communication over the network.

### Solution

A temporary fix was implemented by manually publishing a static transform between the map and laser frames using the following command inside the RViz container:

`ros2 run tf2_ros static_transform_publisher 0 0 0 0 0 0 map laser`

This created a static identity transform, allowing RViz to interpret the incoming laser scan data in the context of the map frame.

### Next Steps

Configure dynamic TF broadcasting from the Raspberry Pi container.(Minobot repo)

---

# Running Motors from Inside the Docker Container

## Objective: 

Enable motor control on an Arduino Mega connected to a Raspberry Pi, from within a Docker container running ROS 2 Jazzy.

### Steps Taken

1. Flashed Arduino Script: Used the Arduino IDE on my laptop to flash the [ROSArduinoBridge.ino](https://github.com/joshnewans/ros_arduino_bridge/blob/main/ROSArduinoBridge/ROSArduinoBridge.ino) sketch onto the Arduino Mega.

2. Established Hardware Connection: 

> * Connected the Arduino Mega to the Raspberry Pi via USB (serial).

> * Device appeared as /dev/ttyACM0.

3. Docker Container Setup:

> * Started the Docker container with serial access using --device=/dev/ttyACM0.

> * Mounted necessary volumes for access to the host devices.

4. Initial Testing:

> * Installed screen inside the container to manually test serial communication.

> * Sent motor commands (e.g., m 100 100), received ok, but motors did not move.

5. Repository Setup and Debugging:

> * Cloned and inspected the firmware repository.

> * Realized the issue was due to incorrect pin connections for the motor driver. Pin's used: 5, 6, 10 and 11

6. Hardware Fix:

> Corrected the motor wiring on the Arduino based on the firmware's expected pin layout.

7. Validation Outside Container:

> * Ran a direct screen test from the Raspberry Pi terminal (not inside Docker).

> * Verified that the motors responded correctly.

8. Final Test Inside Docker:

> * Re-ran the test from within the Docker container on the Raspberry Pi.

> * Successfully controlled motors via serial commands from inside the container.

### Next Steps

1. Mount camera output into the container for vision-based processing.

2. Write a unified docker-compose.yml to define containers, volumes, and device access for both the Raspberry Pi and the laptop.

3. Independently test motor, LiDAR, and camera functionality.

4. Modify the minibot repository to enable autonomous movement using combined sensor input.
