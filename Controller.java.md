### Class
Here is the [class](https://github.com/erkihindo/controller/blob/master/src/main/java/com/github/ros_java/android_ROS/controller/Controller.java).  

### Description  
This is the main parent class.  
The onCreate() function is started when the app is opened. This function makes the app full screen and calls the GuiReader class. Then the IP chooser view is opened.    
The init() is started when you enter your IP, this starts the publishers and listeners.  
On the bottom there are onKeyDown and onGenericMovement classes, these are for tracking BlueTooth Controller inputs.
