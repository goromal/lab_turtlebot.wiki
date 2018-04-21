# Introduction

Now that you have setup everything, both hardware and software. Its time to run the code and start having fun!

This assumes that you have already made sure your own workspace is being sourced both on the OBC and commanding computer and that ROS Networking settings are set correctly.

## TurtleBot

1. ssh into the TurtleBot
2. `roslaunch turtlebot_recorder stream.launch`

This is all you should really need to do on the TurtleBot. This `roslaunch` commands, when working correctly, streams the RGBD image from the TurtleBot and listens to commands.

The error message `Kobuki : malformed sub-payload detected.`. Shouldn't be an issue.

## Commanding Maching

1. `roslaunch turtlbot_cv opencv_control.launch`

The TurtleBot should start to spin in place and an OpenCV window displaying the camera feed should display. If it works, congrats! You can move onto the next section. If not, here's some help.

### Troubleshooting

If the camera feed displays, but the TurtleBot does not spin, this likely means that the TurtleBot is not turned On or that it is not plugged into the OBC via USB.

If an OpenCV window with the camera feed does not display, this is a little trickier of an issue. First, lets make sure you are able to see the data that the TurtleBot is streaming. On your commanding machine run `rqt_image_view`. A window should pop up with a drop down menu. If the `roslaunch turtlebot_recorder stream.launch` command on the OBC ran correctly and your ROS Networking settings are set correctly, you should be able to select "/camera/rgb/image_raw/theora" from the drop down menu. You should now be seeing the live stream of images from the TurtleBot's camera. If that is working, you can close that with control-c. The issue is probably with the python code I'll describe in the next section. (Post an issue because the python code should run correctly out of the box).

If you can't see the image stream, here's a couple of things to check.
1. Did the `roslaunch turtlebot_recorder stream.launch` on the OBC run correctly?
2. Are the OBC's ROS Networking settings set correctly?
3. Are the commanding machine's ROS Networking settings set correctly?

If the TurtleBot spins but no image is displayed, this is really weird, post an issue.

## Making it your own

If everything has worked up until now, congratulations, you are ready to start implementing your own vision algorithms on the TurtleBot. The purpose of all of this setup and code is to make it very easy for you. You should only have to change one file [cv_command.py](https://github.com/goromal/lab_turtlebot/blob/RoboticVision/turtlebot_cv/src/cv_command.py) located in lab_turtlebot/turtlebot_cv/src/cv_command.py. This is the python file that runs on your commanding computer every time you run `roslaunch turtlbot_cv opencv_control.launch`. So, to make it easy on yourself only change this one file.

### cv_command.py

Though the code is commented pretty well, here's a little description of what's happening in the code. If there's one thing you should know, it is that you should only need to add your own code to the `img_callback()` function. This function gets called every time your commanding computer gets a new image from the TurtleBot (about 30 Hz). At the bottom of this function, it calls the function `send_command(v, w)`. This send linear and angular velocity commands to the TurtleBot where v is a linear velocity command (positive = forwards, negative  = backwards) and w is an angular velocity command (positive = turn left, negative = turn right). The other stuff is just ROS piping.

The default OpenCV install that is imported is the one that is installed with ROS. If you want to install the latest OpenCV and import that, the easiest way would probably be to give the import statement a direct path to the new install.

After you finish your awesome project, we'd love to make a branch with a working implementation for others to see! Make a pull request, or make an issue and we will talk about the easiest way to make this happen!

As always if you have any questions or something doesn't work right, make an issue on this repository.

Have fun!
