# Introduction

Assuming you have already followed the instructions on the "TurtleBot Software Setup" page, it is now time to setup your commanding computer. The steps are going to be very similar to what you did in the TurtleBot. I am assuming that you are using your own computer as the commanding computer. If you are using a public computer in the MAGICC lab, realize that you will need to make sure that your workspace is the only one being sourced just as you did in the OBC.

I am also assuming that ROS kinetic or ROS indigo is already installed on the commanding machine. If it is not, a brief introduction to ROS can be found [here](https://magiccvs.byu.edu/wiki/#!ros_tutorials/intro.md). And instructions for installing ROS Kinetic [here](http://wiki.ros.org/kinetic/Installation/Ubuntu).

## First Time Setup

1. Like you did in the OBC you will need to make a ROS workspace (a.k.a. catkin workspace). We'll do that in a new directory like this:
```
mkdir your_new_dir_name
cd your_new_dir_name
mkdir -p catkin_ws/src
cd catkin_ws/src
catkin_init_workspace
cd ..
catkin_make
```
Once again, this should build with no problems.

2. Clone the RoboticVision branch of this repository into the `src` directory in your `catkin_ws`.
```
cd src
git clone -b RoboticVision https://github.com/goromal/lab_turtlebot.git
```

3. Run `catkin_make` again from the `catkin_ws` directory.
```
cd ..
catkin_make
```

4. Follow the same steps from the "TurtleBot Software Setup" page to source your workspace in your `~/.bashrc` file, making sure that yours is the only workspace sourced.

5. Set the ROS Networking variables for the commanding machine. **Note**: These are different values than what you set in the OBC. Pay attention to which ones read "TurtleBotIPaddress" and which ones read "CommandingCompIPaddress".
```
export ROS_MASTER_URI=http://TurtleBotIPaddress:11311
export ROS_HOSTNAME=CommandingCompIPaddress
export ROS_IP=CommandingCompIPaddress
```
If you don't know your IP address, type `ifconfig` in a terminal and look at `inet addr` corresponding to your wifi connection. It'll probably be 192.168.0.something.

Now its time to have some fun!

On to [Running Everything](https://github.com/goromal/lab_turtlebot/wiki/Running-Everything).