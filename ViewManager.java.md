### Class
Here is the [class](https://github.com/erkihindo/controller/blob/master/src/main/java/com/github/ros_java/android_ROS/controller/ViewManager.java).  

### Description  
This class is where all the inputs are being held. By inputs I mean joysticks, button, etc.  

There are a lot of define___, which initiate the objects. Initiating means binding them to variables, making them visible, if they aren`t and defining their trackers. For example the defineEditTextFields() function binds the object to the variable, then makes the view visible and then adds a listener, that take data from it whenever the text value is changed.