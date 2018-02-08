# Hover Packet movement tracker - 2/7/2018
This is implemented through the MovementRecorder Class. This class and its functions are called by the PacketControl whenever it sends a HoverPacket to the CrazyFlie during autonomous flight mode.

It currently uses the HoverPacket's Vx/Vy and the PacketController's gCommandRate to calculate distance moved.

This class and its values are to be used during map drawing to indicate where the drone is.