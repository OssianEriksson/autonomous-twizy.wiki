This guide is intended to work in chronological order. Skip ahead only if you know what you are doing (which sounds scary, but what is described shouldn't be too hard to grasp).

# Installation

## Operating System

Developed and tested on Ubuntu 20.04 (Focal Fossa), which can be dual booted alongside other operating systems. Further instructions assume you are running on Ubuntu:

After you install the OS and before going further you should upgrade firmware:
```sh
sudo apt update
sudo apt upgrade
```
then reboot. Skipping this step might prevent self-built drivers from loading.

## ROS

Get the Desktop-Full Install of [ROS Noetic](http://wiki.ros.org/noetic/Installation/Ubuntu), and also follow provided instructions on Environment setup and Dependencies for building packages.

### Create the Workspace

```sh
mkdir -p ~/autonomous-twizy/src
```

## Set Up Git and Github

1. Install git
   ```sh
   sudo apt install git
   ```

2. Create a [Github](https://github.com/) account

3. [Add a new SSH key to your GitHub account](https://docs.github.com/en/github/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account)

4. Clone the repo
   ```sh
   git clone git@github.com:OssianEriksson/autonomous-twizy.git ~/autonomous-twizy/src
   ```

## Webots

Install webots with apt using instructions [here](https://www.cyberbotics.com/doc/guide/installation-procedure#installing-the-debian-package-with-the-advanced-packaging-tool-apt), and make sure the `WEBOTS_HOME` environment variable is set correctly:
```sh
echo export WEBOTS_HOME=/usr/local/webots >> ~/.bashrc
source ~/.bashrc
```

## canlib

Download Kvaser's Linux Drivers using instructions under "Installing the Driver" [here](https://www.kvaser.com/canlib-webhelp/section_install_linux.html#Installing-the-driver). Note that only the driver (linuxcan) is required, you can skip the SDK (kvlibsdk).

<!--
## libsbp

Clone the libsbp repo using
```sh
cd
git clone https://github.com/swift-nav/libsbp
cd libsbp/c
```
and follow further installation instructions from [here](https://github.com/swift-nav/libsbp/tree/master/c).
-->

## Python Packages

Some python packages are not available in the rosdep index. To install them manually, start by installing the python package manager pip with
```sh
sudo apt install python3-pip
```

Then install required python packages:
```sh
pip3 install canlib sbp
```

## Rosdep

```sh
cd ~/autonomous-twizy
sudo rosdep init
rosdep update
rosdep install -i --from-path src --rosdistro $ROS_DISTRO -y
```

# Buildning

Build all packages using the commands
```sh
cd ~/autonomous-twizy
catkin_make
source devel/setup.bash
```

To remove the need to source `devel/setup.bash` in every new terminal, run
```sh
echo source ~/autonomous-twizy/devel/setup.bash >> ~/.bashrc
```

# Running Tests

First make sure to [build all packages](#buildning).

## Run All Tests

```sh
catkin_make run_tests
```

## Run Specific Test

To run a specific python unittest, use
```sh
nosetests3 <path/to/file.py> [--nocapture]
```
where `--nocapture` allows the tests to print directly to the console.

To instead run a specific rostest launch (test) file, use
```sh
rostest <package_name> <test_file.test> [--text]
```
where `--text` prints the test log (including stdout) directly to the console instead of saving the result to a file for later viewing.

# Run Example Simulation

Make sure to first [build all packages](#buildning).

## Keyboard Controllable Webots Simulation 

The following command will start an example simulation where you can drive the car with your keyboard:
```sh
roslaunch twizy_examples webots_keyop.launch
```