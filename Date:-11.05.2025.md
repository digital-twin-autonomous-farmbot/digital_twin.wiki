# Test LiDAR

Run the conatinerts an both machines. 
For the Laptop:

xhost +local:docker

sudo docker run -it --rm --network host --env="DISPLAY=$DISPLAY" --env="QT_X11_NO_MITSHM=1" --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" grahanoi95/minibot_image

export ROS_DOMAIN_ID=42
export ROS_AUTOMATIC_DISCOVERY_RANGE=off
export ROS_STATIC_PEERS=<peer-IP>