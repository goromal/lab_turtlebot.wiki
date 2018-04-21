# Introduction

This page will describe the software setup required to run the basic code included in this repository. As long as the login/wifi settings have not changed on the TurtleBot, you should be able to do everything with the on board computer (OBC) running headless.

All required information of the TurtleBot should be printed on labels on the top. This includes username, password, wifi network, IP address. In the code snippets on this page, substitute the TurtleBot's information for the phrases such as "username" or "IPaddress".

You will need another computer on which the images are processed and the commands are sent from. Throughout this page the TurtleBot's computer will be referred to as the **OBC** and the second computer and the **commanding computer**.

## First Time Setup

Make sure you have followed the instructions from the Hardware page of the wiki. Then turn on the TurtleBot and connect the commanding computer to the appropriate wifi network. Then follow the following steps.

1. ssh into the OBC from the commanding computer. It should ask for the OBC's password.
```
ssh username@IPaddress
```
Note: if this command hangs or fails, it may be that the OBC hasn't connected to the wifi yet. Give it a minute or two to turn on and connect to the wifi. To test if the OBC has connected yet, you can try to ping the OBC with:
```
ping IPaddress
```
You should receive bytes back from the OBC's IP address when it is connected. If both of these fail, it is likely that you are on the wrong wifi network, or the TurtleBot's networking information has changed. You can always plug the OBC into a monitor to see what wifi network it is connected to. Additionally you can run:
```
ifconfig
```
on the OBC to find its IP address.

2. Make a directory for your files on the OBC.
```
mkdir your_new_dir_name
```
3. Make a catkin workspace inside of your new directory.
```
cd your_new_dir_name
mkdir -p catkin_ws/src
cd catkin_ws/src
catkin_init_workspace
cd ..
catkin_make
```
Following these commands, the work space should make, spitting out many lines of text with no errors.

4. Clone the RoboticVision branch of this repository into `catkin_ws/src` of your new directory.
```
cd src
git clone -b RoboticVision https://github.com/goromal/lab_turtlebot.git
```

5. Then make the work space again now that it has the TurtleBot packages in it. `catkin_make` must be run from the `catkin_ws` directory, not inside of `src`. If it is successful, you should see many lines of text and no errors (usually red).

Yay! Your workspace is all setup. You only have to follow the above steps once if you do it correctly.

## Sourcing your Workspace

This is where you are going to fight with other teams. Not really, but you have to make sure your stuff is running, not another team's.

ROS needs to know which of all of the catkin_ws's it needs to run code from. It is the least confusing if only one workspace is sourced at a time. For this reason, and so that you don't have to manually source the workspace every time you want to run something, we source the workspace in the `.bashrc` file. Edit the `~/.bashrc` file so that it only sources your workspace. All sourcing will happen at the bottom of this file (probably in the last 50 lines). Look for anything that says:
```
source /some/path/devel/setup.bash
```
Comment all of those out with a `#` and make a new line that reads:
```
source ~/your_new_dir_name/catkin_ws/devel/setup.bash
```
Note: It is likely that a separate file `~/.rosrc` is sourced from within `~/.bashrc` so you may need to check this file too. Careful not to comment out the line:
```
source /opt/ros/kinetic/setup.bash
```
or else ROS won't run correctly.

Once you have made sure that yours is the only workspace being sourced, resource your bash with
```
source ~/.bashrc
```

If you have done everything right, you should be able to type:
```
roscd turtlebot_cv
```
and have it take you into a directory that is contained in your workspace. If it takes you to someone else's, you may need to quit your ssh session and ssh back in (to clear any previously sourced workspaces).

## ROS Networking

The last thing you need to do is to make sure that the ROS networking settings are set correctly. In either `~/.bashrc` or `~/.rosrc` there should be three uncommented lines that read:
```
export ROS_MASTER_URI=http://IPaddress:11311
export ROS_HOSTNAME=IPaddress
export ROS_IP=IPaddress
```

Make sure these lines are there and that the IPaddress is correct. (The same one you used to ssh into the TurtleBot).

With all of this done, you are ready to setup the commanding computer.

On to [Commanding Computer Software Setup](https://github.com/goromal/lab_turtlebot/wiki/Commanding-Computer-Software-Setup).