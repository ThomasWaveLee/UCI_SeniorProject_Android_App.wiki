# TODO
## Drone Side Positioning
The drone has built-in position estimators, but i haven't been able to gather the data. I need to look into the values it generates and what they mean.

## Display on our drawn map
Waiting on Paolo to finish map drawing module to use phone position and drone position to display on map.
___________________________________________________________________
# Completed Tasks
## Hover Packet movement tracker - 2/7/2018
This is implemented through the MovementRecorder Class. This class and its functions are called by the PacketControl whenever it sends a HoverPacket to the CrazyFlie during autonomous flight mode.

It currently uses the HoverPacket's Vx/Vy and the PacketController's gCommandRate to calculate distance moved.

This class and its values are to be used during map drawing to indicate where the drone is.

________________________________________
Position Tracking Screenshot:
![Imgur](https://i.imgur.com/VmLSE3Y.png)
_________________________________________