### Class
Here is the [class](https://github.com/erkihindo/controller/blob/master/src/main/java/com/github/ros_java/android_ROS/controller/Publisherr.java).  

### Description  
This is the publishing class.  
Here are all the different message it can send currently: [link](https://github.com/erkihindo/controller/wiki/publisher-message).  
It has a message type, topic and datas variable. The message type chooses the message structure, topic the channel and datas chooses which input data to use for the message. It also has a waitTime variable, which defines the time waited after sending the next message.  
The create___Message() functions take the gui.txt "data:" list and bind the input data to the message one by one. Most create___Message() are for the default message types, so they only have one field.  

