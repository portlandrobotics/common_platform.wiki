This page covers the installation of ROS 2 on a Raspberry Pi 4 along with MicroROS running on the Teensy 4.0

To begin, install a aspberry Pi (preferably a Pi 4 with at least 4GB of memory) onto the Parts Common Placform (PCP).  To do this, use appropriate length M2.5 standoffs, using the four holes in the PCBs which match the Pi mounting holes.  To power the Pi, you can use either the 5V power rail available on JXX or, while tethered, the USB C or microUSB jack on the Pi (to avoid draining the batteries).

The communications between the Pi and the Teensy will be via USB so use a short USB cable to attach the two.  Before you connect the USB, first cut the solder bridge on the Teensy 4 (see instructions here XXX).

To install ROS 2 on the Pi, you will first need to install a 64 bit version of Linux.  We have been using Raspbian 64 bit.  After creating a microSD card by following the Raspbian 64 instructions, remember to create an empty ssh.txt file in the boot partition. If you plan on using WiFi networking to access your PI, you will also need to set up a wpa_supplicant.conf with your WiFi network credentials.

Once you are able to ssh into your Pi, you should add your ssh key to the Pi for convenience.  Then do the following steps to install ROS 2:

- Install Docker (https://phoenixnap.com/kb/docker-on-raspberry-pi)
- Use this template (https://github.com/sdixon99/ros2_container) to create a new repository of your own (called, for example, ros_ws) and then clone that repository on the Pi.
- If necessary, install Visual Studio Code on your workstation.  Note that this is not strictly necessary but will make later installation and development much more convenient.
-Use this repo to set up VSCode/Docker/ROS2: https://github.com/sdixon99/ros2_container

- open remote repo directory in VSCode (via ssh remote).  Answer yes to "reopen in container" question

The container will be built on RPi if necessary and the ros2_ws will be opened

It is also possible to use the included Dockerfile to build the container manually on the RPI.  To run the container manually use a command like
``docker run --rm -it --user ros -v `pwd`:/home/ros/ws <container id> bash``
which will do basically what the VSCode "new terminal" command does while using the Remote Container extension.
- Open a new terminal in VS Code and it will open a shell within the Docker container so you can start using ROS 2 from the command line.
- Try, for example, ``source /opt/ros/foxy/setup.bash`` to setup the ros environment and then, for example ``ros2 topic list``

