# Creat minibot_image

Today, another attempt was made to create a Docker image containing the full setup of the minibot repository. For this, the base image `osrf/ros:jazzy-desktop` was used. The packages and repositories described in the setup were installed, including the following two libraries:

* libserial-dev

* x11-xserver-utils

The first library was necessary for the `diffdrive_arduino` repository, and the second enabled GUI output on a Windows machine using the XLaunch application.

Several attempts were made to write a functional Dockerfile, but none were successful. The correct configuration could not be found. To shortcut this process, a different approach was followed:

The `osrf/ros:jazzy-desktop` image was run with an interactive terminal. Inside the container, the setup steps from `digital-twin-autonomous-farmbot/minibot.git` were followed—excluding the installation of the minibot repository itself. The container was then committed as a new image, which was pushed to Docker Hub, making it available on all devices.

This approach is not ideal but served as a functional and quick shortcut.

Now, the image can be used in a docker-compose file as the base installation. The minibot repository can be mounted via volumes to keep it dynamically accessible.