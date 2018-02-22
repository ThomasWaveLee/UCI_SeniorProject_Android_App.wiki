# Work updates

## 2/15
The instructions now work with commanding the Crazyflie. I added a "Go!" button that starts the route only once a route has been identified from Paolo's activity. I have also started to work on incorporating the phone's accelerometer to keep track of the user distance.

## 2/9
I added more customization to the app, with another bar for adjusting drone distance. There is also a toggle to reveal the hidden manual mode for testing purposes. I also connected the results from Paolo's mapping activity to the main activity to convert them into instructions for the Crazyflie.

![User Interface](https://i.imgur.com/pMUOns2.png)


## 2/2
I worked on merging Paolo's code with the map activity with mine. I also added another bar for users to adjust the speed of the drone. Thomas made an interface for manually sending commands to the drone, so I tried to make that as its own activity that will only be used for testing. However, the connection to the drone is lost when switching activities, so I am still looking into passing the PacketControl object between activities.


## 1/26
I started working on creating the user interface on our Android app. I worked with BitCraze's crazyflie client app in which users manually control their drones with joysticks. I changed the layout of the app to be more minimal and look like the design we came up with in our project plan. I removed the joysticks and added a bar to control the distance the drone leads the user by.