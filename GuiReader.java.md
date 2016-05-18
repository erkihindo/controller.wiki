### Class
Here is the [class](https://github.com/erkihindo/controller/blob/master/src/main/java/com/github/ros_java/android_ROS/controller/GuiReader.java).  

### Description  
This class which reads the gui.txt file and generates the settings.  

As the names say, it will first try to readFromSD() and then readFromRAW(). Then it will cut the file into lines as go through each line. The ___handlers are called, according to what the parent line`s type is(inputs/listener/publishers). Every handler either makes an object visible, moves it, resizes it or gives it a value of some sort.   

It also appends the publishers and listeners to the Controller classes lists.