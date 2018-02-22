# Implemented Class: MovementTracker
## Members
These members are to store position with relation to the map

mXpos - stores X position

mYpos - stores Y position

mCurrentAngle - stores current angle

## Methods
incrementX - increments X

incrementY - increments Y

incrementAngle - increments angle

incrementAll - increments X,Y,and angle
________________________________________________________________
# TODO
## Drone Side Positioning
The drone has built-in position estimators, but i haven't been able to gather the data. I need to look into the values it generates and what they mean.

## Display on our drawn map
Waiting on Paolo to finish map drawing module to use phone position and drone position to display on map.
___________________________________________________________________
# Completed Tasks
## Integration with routing instructions - 2/21/2018
Added routing based orientation to drone position updates.
Cleaned up PacketControl liftoff() function to be more readable by abstracting packetSenderThread run() function.
Added user position variables to MovementRecorder and changed implemented functions to specify Drone position.
Added control loop for backtracking to user. Not implemented
## Hover Packet movement tracker - 2/7/2018
This is implemented through the MovementRecorder Class. This class and its functions are called by the PacketControl whenever it sends a HoverPacket to the CrazyFlie during autonomous flight mode.

It currently uses the HoverPacket's Vx/Vy and the PacketController's gCommandRate to calculate distance moved.

This class and its values are to be used during map drawing to indicate where the drone is.

________________________________________
Position Tracking Screenshot:
![Imgur](https://i.imgur.com/VmLSE3Y.png)
_________________________________________