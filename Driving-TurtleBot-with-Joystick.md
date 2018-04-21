As an alternative to driving the TurtleBot from code as in the cv_command.py file, you can drive the TurtleBot with a joystick. The code that already exists in this package is meant to be used with the Logitech Extreme 3D Pro joystick. The MAGICC lab has one of these you are most likely free to use, you might just have to ask around to find where it is.

To drive the TurtleBot with the joystick, on the commanding computer run:
```
roslaunch turtlebot_commander logitech_control.launch
```

If you do choose to drive the TurtleBot with the joystick, just comment out line 40 of [cv_command.py](https://github.com/goromal/lab_turtlebot/blob/697a995f85e55f2870e2a0f116802ebaae159f7e/turtlebot_cv/src/cv_command.py#L40) and you can still use cv_command.py to do vision algorithms. This is still run on the commanding machine with:
```
roslaunch turtlbot_cv opencv_control.launch
```