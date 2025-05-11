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

Configure dynamic TF broadcasting from the Raspberry Pi container.
