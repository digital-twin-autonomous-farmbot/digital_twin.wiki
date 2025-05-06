# Creat a docker container for the minibit project.

Firat thw osrf/ros:jazzy-desktop image was pulled, and run. Then it was comfiremed that the image is build on a Ubuntu 24.04. 
The in a test conatiner the setting steps from the minibot projects where installed and tested. 
To see if the LiDAR can be run and the date can be shown a differen conatiner was run with the command: 

docker run -it --rm --env="DISPLAY=$DISPLAY" --env="QT_X11_NO_MITSHM=1" --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" --device=/dev/ttyUSB0 osrf/ros:jazzy-desktop

To test the AI raspberry pi camere, the raspbery pi os 64-bit was flashed on the sd card. 
The the necessary library was installed: 

sudo apt install imx500-all

reboot

rpicam-hello -t 0s --port-process-file /usr/share/rpi-camera-assets/imx500_mobilenet_ssd.json --viewfnder-width 1920 --viewfinder-height 1080 --framerate 30

Worked

Next the docker image for jazzy desktop needed to be build on the respberry pi,
this needed some additional steps since there wasn't a image for the arm format, which is required on a raspberry pi. 
Therefore a Dockerfile was creadted to build a jazzy-desktop image for the raspberry pi. As a tamplet the [dockerfile](ros/jazzy/ubuntu/noble/desktop/Dockerfile) form the Repository [docker_images](https://github.com/osrf/docker_images.git) was used. 

```Dockerfile
# Use ARM64 version of the ros:jazzy-ros-base-noble image
FROM arm64v8/ros:jazzy-ros-base-noble

# Install ROS Jazzy Desktop
RUN apt-get update && apt-get install -y --no-install-recommends \
    ros-jazzy-desktop=0.11.0-1* \
    && rm -rf /var/lib/apt/lists/*
```

Build command

``` 
sudo docker build -t ros:jazzy-arm64-desktop .
```

run command: 

```bash
sudo docker run -it --rm --env="DISPLAY=$DISPLAY" --env="QT_X11_NO_MITSHM=1" --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" --device=/dev/ttyUSB0 ros:jazzy-arm64-desktop
```
