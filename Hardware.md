# TurtleBot

![turtle](images/turtle.png)

The TurtleBot is a simple robot with a GIGABYTE Brix onboard computer (OBC) and an RGBD camera mounted to the front. To allow the TurtleBot to navigate anywhere, the OBC is run headless during operation. The Brix does have an HDMI port that you may connect a monitor to for troubleshooting. If everything in this tutorial works correctly, you shouldn't have to do that though.

I will first describe how the hardware on the TurtleBot should be set up and then describe how to care for it (i.e. how to charge the LiPo batteries and the TurtleBot's battery). It is important that everyone takes good care of the TurtleBot because we only have one that works (normally). Also LiPo battery care is very important because LiPo's can become very dangerous when not taken care of correctly (https://www.youtube.com/watch?v=EseOhC8n7ro). Never run a LiPo battery under 10%. If you do not know how to check how much charge a LiPo has or how to charge one, please read the last section on this page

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

When you turn on the TurtleBot, a green light labeled "Status" should come on located on the front panel, shown above. If it is anything other that green, it probably means the TurtleBot's battery is low or dead and needs to be recharged. Make sure to turn the TurtleBot off and plug it into charge when you are done.

### Charging the TurtleBot

As mentioned above, the TurtleBot does not run off of the loose LiPo battery; it has its own battery. Batteries need to be charged. Whenever you are not using the TurtleBot, place it back on the charger. The light on the top of the charger blinks green when its charging and is red if its not charging. Make sure the light is blinking green before you leave it. Here are pictures of the charger with and without the TurtleBot on it so that you know what you are looking for in the room.

![TurtleBot on Charger](images/OnCharger.JPG)

![Charger without TurtleBot](images/OffCharger.JPG)

### LiPo Batteries

The loose LiPo battery on the TurtleBot is solely for the OBC. It should be a 3S (3 cell) LiPo battery. The easiest way for me to know how many cells it has is the count the small lead wires. Excluding the large red and black power leads, there should be 4 colored leads. Black is the common ground lead and each color pertains to the positive lead of an individual cell. Therefore (# of small leads - 1 = # of cells).

It is very important that the LiPo is taken good care of so that it is safe for everyone and lasts a long time. Before you begin to work with the TurtleBot, check the charge of the LiPo. This is done with a small battery checker as shown below. Plug the small leads into the side pins of the checker with the black lead on top. The battery checker should beep and display information on its screen including a charge percentage. Never run a LiPo battery under 10% charge.

![LiPo Check](images/LiPoCheck.JPG)

**Important**: If the LiPo is plugged into anything the battery will drain. Always unplug the battery from everything when you are done. Turning off the OBC and the TurtleBot is not enough.

### How to Charge a LiPo Battery

This is a very useful thing to learn. If a battery is running low on charge, please follow these instructions to charge it.

1. Locate the LiPo charger (traditionally in the battery room, if you don't know where that is, ask)
2. Make sure the LiPo charger is plugged into power.
2. Select a port on the charger and make sure it has red and black leads with the connector that matches the connector on your battery. It should also have several small leads attached to a small board with several open connectors (see picture below).
3. Plug your battery red/black leads into the leads coming from the charger. Make sure red wire goes to red wire goes to red port on the charger. 
4. Plug the small leads from your batter into the small board coming from the charger. Each available connector on the board corresponds to a different number of cells of the battery. Your battery's connector should only fit one.
5. On the charger port where you battery is plugged in select "LiPo Balance".
6. Change the current (bottom left number with an A after it). The max current you should charge a battery at is typically calculated with (max charge current = # mAh / 1000). (i.e. a 5000 mAh battery can be charged at max 5.0A). The battery should say how many mAh it is on the label.
7. Change the number of cells so that the bottom right number is correct. (For the TurtleBot batteries it should read 11.1V(3S)).
8. Check to make sure everything is plugged in correctly and the numbers of the screen of the corresponding port are correct. (Setup should look like the pictures below).
9. Press and hold "Start" until it beeps.
10. The charger will then ask you to confirm. Press "Start" again if everything is correct.
11. Close the metal lid and **Do not leave a charging battery unattended** 
12. Charger will beep when charging is finished.

There are painted rocks for you to take to your workplace to remind you that you have a battery charging. If you are a robotic vision student and will not be close by, hand a painted rock to someone in the MAGICC lab and ask them if they will unplug the battery when it is done charging.

![LiPo Charge](images/LiPoCharge.JPG)
![LiPo Settings](images/LiPoSettings.JPG)

On to [TurtleBot Software Setup](https://github.com/goromal/lab_turtlebot/wiki/TurtleBot-Software-Setup).
