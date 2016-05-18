### Class
Here is the [class](https://github.com/erkihindo/controller/blob/master/src/main/java/com/github/ros_java/android_ROS/controller/InputManager.java).  

### Description  
This class is where all the inputs' data is being held and converted.  
The first two __JoystickData() functions take data from the joysticks and calculate for example the joystick's distance from the middle point.  

The rest are functions, which convert the fields into other classes. For example The leftjoystick's X coordinate to a String: getText()-> leftJSx -> 0 -> "0"