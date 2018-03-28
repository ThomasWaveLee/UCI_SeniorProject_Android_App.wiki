# Intro
This work is based off of the CrazyFlie Android Client and using it to communicate to the Crazyflie.
__________________________________________
# Implemented Class: PacketControl
## Members 
mVx - base set x velocity

mVy - base set y velocity

mYawRate - base set yaw rate

mZdistance  - base z distance to hover at

mCrazyFlie - pointer to connected crazyflie

mControls - pointer to app's control settings

mMovementRecorder - MovementTracker class to hold position values

mQueue - queue that holds commands to be sent to the crazyflie

## Methods
goRight/Left/Forward/Back - commands to put into queue to be sent to crazyflie that control x/y position

turnRight/left - commands to ave the crazyflie turn left or right

liftoff - starts the packet sender thread to control the crazyflie

land - turns off packet sender thread and has the crazyflie land

incrementXDistance - increments mZdistance by parameter value. Alters height that the crazyflie attempts to hover at.
__________________________________________
# Work Done
## Current Task
Progress halted as of 2/6/2018 to work on phone-side drone positioning.(Keeping track of where the phone believes the drone is at)

## Debugging - 3/14/2018
Some logic and calculations errors when creating commands of the drone, These errors caused the drone to turn too far and go off path.

## HoverPacket - 1/23/2018
Hover packet is implemented into the PacketControl class. We can now have the drone hover in place and move. Also implemented is a queue to tell  the drone where to move.

The queue can be controlled by using PacketControl's goLeft/Right/Forward/Back methods. These methods can put a command into the queue to be sent. They have parameters for distance and velocity.


[Demo of flight](http://www.youtube.com/watch?v=wyVse1KvvJg "")

## Updating to newer Crazyflie Java Lib - 1/22/2018
On 1/22/2018 while looking for newer Crazyflie firmware I found that there was a more recent version of the Java library and worked to bring this  newer version into the project. There were some problems due to the Java library having been adapted to work with generic Java and not Android Java. The major issue was in the CrazyFlieUsbInterface interface. The base version used the javax.usb while Android uses android.hardware.usb. These conflicting classes required me to make a change in the interface. The fix may break the interface, but this is unknown since we are not using Usb connection and the fix was made to compile correctly.

## BLE Downlink - 1/15/2018
The app branch that we started working on didn't have BLE downlink written, so I implemented a rudimentary version. From what I can tell it works just fine. Changes are found in BLELink.java.
The downlink isn't very useful because it takes several minutes to set-up. The average time measured is 7 minutes, This isn't reasonable because in a practical use case a user would take one or two minutes to read instructions and provide needed input.
