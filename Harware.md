# TurtleBot

![turtle](images/turtle.png)

The TurtleBot is a simple robot with a GIGABYTE Brix onboard computer (OBC) and an RGBD camera mounted to the front. To allow the TurtleBot to navigate anywhere, the OBC is run headless during operation. The Brix does have an HDMI port that you may connect a monitor to for troubleshooting. If everything in this tutorial works correctly, you shouldn't have to do that though.

I will first describe how the hardware on the TurtleBot should be set up and then describe how to care for it (i.e. how to charge the LiPo batteries and the TurtleBot's battery). It is important that everyone takes good care of the TurtleBot because we only have one that works (normally). Also LiPo battery care is very important because LiPo's can become very dangerous when not taken care of correctly (https://www.youtube.com/watch?v=EseOhC8n7ro).

## Setup

The OBC should have 3 things plugged into it:
- Power (a barrel jack that comes from a power converted that connects to the LiPo)
- RGBD camera (USB)
- TurtleBot (USB, plugs into the front port on the TurtleBot labeled "USB" as shown below)

![Front Panel](images/Front.JPEG)

Note: The XBox Kinect is not currently used on the TurtleBot and should not be plugged into anything.

## Power

The TurtleBot and OBC have independent power and independent On/Off switches. Both the OBC and the TurtleBot must be turned On for your code to work! The power switch for the OBC is located on its top surface. The power switch for the TurtleBot is located on the side near the bottom as shown here.

![Power Switch](images/OnOff.JPG)

When you turn on the TurtleBot, a green light labeled "Status" should come on located on the front panel, shown above. If it is anything other that green, it probably means the TurtleBot's battery is low or dead and needs to be recharged.

### Charging the TurtleBot

As mentioned above, the TurtleBot does not run off of the loose LiPo battery; it has its own battery. Batteries need to be charged. Whenever you are not using the TurtleBot, place it back on the charger. The light on the top of the charger blinks green when its charging and is red if its not charging. Make sure the light is blinking green before you leave it. Here are pictures of the charger with and without the TurtleBot on it so that you know what you are looking for in the room.

![TurtleBot on Charger](images/OnCharger.JPG)

![Charger without TurtleBot](images/OffCharger.JPG)


