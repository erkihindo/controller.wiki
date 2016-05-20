This is an app, which controlles a robot using WiFi and ROS Indigo.


This app was started, using this [ROS tutorial ](http://wiki.ros.org/android/Tutorials/indigo/Installation%20-%20ROS%20Development%20Environment).  



## How it works  
After opening, it searches the phone's SD-card for a settings file named `gui.txt`. This file holds the info about what to show, where to show it and what the Publishers and Listeners do.  
If it can`t find it on the SD-card then it opens one, which is here in the res/[raw folder](https://github.com/erkihindo/controller/blob/master/src/main/res/raw/gui.txt)

## Want to download/develop it?  

If you want to develop something using my app, then follow the [Full install guide](https://github.com/erkihindo/controller/wiki/Full-installation-guide).  
If you don`t know how to create custom message .jars, then I also made this [guide](https://github.com/erkihindo/controller/wiki/Custom-message-.jars).  
Wanna add more widgets to the controller like 20 buttons? Check out this [guide](https://github.com/erkihindo/controller/wiki/Adding-new-widgets-to-the-controller).  

Then get to know the [gui](https://github.com/erkihindo/controller/wiki/gui.txt-guide) and [classes](https://github.com/erkihindo/controller/wiki/Classes) structure.