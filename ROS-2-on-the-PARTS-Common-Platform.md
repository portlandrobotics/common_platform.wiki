This page covers the installation of ROS 2 on a Raspberry Pi 4 along with MicroROS running on the Teensy 4.0

To begin, install a aspberry Pi (preferably a Pi 4 with at least 4GB of memory) onto the Parts Common Placform (PCP).  To do this, use appropriate length M2.5 standoffs, using the four holes in the PCBs which match the Pi mounting holes.  To power the Pi, you can use either the 5V power rail available on JXX or, while tethered, the USB C or microUSB jack on the Pi (to avoid draining the batteries).

The communications between the Pi and the Teensy will be via USB so use a short USB cable to attach the two.  Before you connect the USB, first cut the solder bridge on the Teensy 4 (see instructions here XXX).

To install ROS 2 on the Pi, you will first need to install a 64 bit version of Linux.  We have been using Raspbian 64 bit.  After creating a microSD card by following the Raspbian 64 instructions, remember to create an empty ssh.txt file in the boot partition. If you plan on using WiFi networking to access your PI, you will also need to set up a wpa_supplicant.conf with your WiFi network credentials.

Once you are able to ssh into your Pi, you should add your ssh key to the Pi for convenience.  Then do the following steps to install ROS 2:

- Install Docker (https://phoenixnap.com/kb/docker-on-raspberry-pi)
- Use this template (https://github.com/sdixon99/ros2_container) to create a new repository of your own (called, for example, ros_ws) and then clone that repository on both your workstation and the Pi.
- If necessary, install Visual Studio Code on your workstation.  Note that this is not strictly necessary but will make later installation and development much more convenient.
- In VS Code settings, change the docker.host setting to be "ssh://pi@pihostname"  where you substitute either the hostname or IP address of your Pi for "pihostname".  This tells VS Code that Docker will be running on your Pi instead of on your workstation.
- In VS Code, open the local clone of ros_ws that you just created and answer yes when it asks to reopen in a container.  This will take a little while the first time because VS Code will be downloading ROS 2 (Foxy) and creating a Docker container on your Pi to run it in.
- Once this finishes, you will see the contents of the ros_ws directory in VS Code.  Note that this is the directory on your Pi and not the one local to your workstation.  Also, this directory is open within the context of the Docker container and thus has access to ROS 2 running in the container.
- Open a new terminal in VS Code and it will open a shell within the Docker container so you can start using ROS 2 from the command line.
- Try, for example, ``source /opt/ros/foxy/setup.bash`` to setup the ros environment and then, for example ``ros2 topic list``

