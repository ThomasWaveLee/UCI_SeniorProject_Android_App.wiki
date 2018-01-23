# Intro
This project is based upon the CrazyFlie Android Client found [here](https://github.com/bitcraze/crazyflie-android-client). There are various problems with the version of the app that we branched off of. Most noticeably is the lack of clear app hierarchy. Unfortunately cleaning the whoel project is likely to waste too much time and we have currently opted not to clean it up.
# Work Done
## BLE Downlink - 1/15/2018
The app brnahc that we started working on didn;t have BLE downlink written, so I implemented a rudimentary version. From what I can tell it works just fine.

## Updating to newer Crazyflie Java Lib - 1/22/2018
On 1/22/2018 while looking for newer Crazyflie firmware I found that there was a more recent version of the Java library and worked to bring this  newer version into the project. There were some problems due to the Java library having been adapted to work with generic Java and not Android Java. The major issue was in the CrazyFlieUsbInterface interface. The base version used the javax.usb while Android uses android.hardware.usb. These conflicting classes required me to make a change in the interface. The fix may break the interface, but this is unknown since we are not using Usb connection and the fix was made to compile correctly.

## Current Task
Currently wroking on using HoverPacket to get the drone to hover in place and later to use it as movement control.