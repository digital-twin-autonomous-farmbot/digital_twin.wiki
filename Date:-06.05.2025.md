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