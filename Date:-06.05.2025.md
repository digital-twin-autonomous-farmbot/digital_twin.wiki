# Create a Docker Container for the Minibit Project

First, the `osrf/ros:jazzy-desktop` image was pulled and run. It was then confirmed that the image is based on Ubuntu 24.04. In a test container, the setup steps from the Minibit project were installed and tested. 

To check if the LiDAR could be run and the data could be displayed, a different container was started with the following command:

```bash
docker run -it --rm --env="DISPLAY=$DISPLAY" --env="QT_X11_NO_MITSHM=1" --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" --device=/dev/ttyUSB0 osrf/ros:jazzy-desktop

To test the AI Raspberry Pi camera, the Raspberry Pi OS 64-bit was flashed onto the SD card. Then, the necessary library was installed:
```bash
sudo apt install imx500-all
``` 

After rebooting, the camera test was performed using:

```bash
rpicam-hello -t 0s --port-process-file /usr/share/rpi-camera-assets/imx500_mobilenet_ssd.json --viewfnder-width 1920 --viewfinder-height 1080 --framerate 30
``` 

It worked!

Next, the Docker image for Jazzy Desktop needed to be built on the Raspberry Pi. This required additional steps, as there wasn’t an image available for the ARM architecture, which is required for the Raspberry Pi.

To resolve this, a Dockerfile was created to build the Jazzy Desktop image for ARM. As a template, the [Dockerfile](ros/jazzy/ubuntu/noble/desktop/Dockerfile) from the [docker_images](https://github.com/osrf/docker_images.git) repository was used.

```Dockerfile
# Use ARM64 version of the ros:jazzy-ros-base-noble image
FROM arm64v8/ros:jazzy-ros-base-noble

# Install ROS Jazzy Desktop
RUN apt-get update && apt-get install -y --no-install-recommends \
    ros-jazzy-desktop=0.11.0-1* \
    && rm -rf /var/lib/apt/lists/*
```

### Build command

``` 
sudo docker build -t ros:jazzy-arm64-desktop .
```

### run command: 

```bash
sudo docker run -it --rm --env="DISPLAY=$DISPLAY" --env="QT_X11_NO_MITSHM=1" --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" --device=/dev/ttyUSB0 ros:jazzy-arm64-desktop
```
It worked! The container could be accessed, and the [rplidar_ros](https://github.com/Slamtec/rplidar_ros) package was installed. The test command ros2 launch rplidar_ros view_rplidar_a2m12_launch.py was executed, and the LiDAR was running with data points displayed in RViz2.


## Next Steps
1. Extend the Dockerfile for the Raspberry Pi to include all necessary packages and repositories.

1. Establish a connection between the container on the laptop and the container on the Raspberry Pi.

1. Try to run the motors on the Raspberry Pi.

1. Add a volume so that images from the camera are shared and accessible within the container (on the Raspberry Pi).