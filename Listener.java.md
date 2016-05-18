### Class
Here is the [class](https://github.com/erkihindo/controller/blob/master/src/main/java/com/github/ros_java/android_ROS/controller/Listener.java).  

### Description  
This is is the subscriber class, which will fetch messages from the robot. This class binds the r.id.text object to a RosTextView. The setMsgTyp() decides, which style of RosTextView it needs to bind to it.   
Here are the types of messages already defined: [link](https://github.com/erkihindo/controller/wiki/listener-messages).  
The listenFor___() functions are the message handlers. They get the message to the text field and show it.
