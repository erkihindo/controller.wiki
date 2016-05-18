### Class
Here is the [class](https://github.com/erkihindo/controller/blob/master/src/main/java/com/github/ros_java/android_ROS/controller/RosImageView2.java).  

### Description  
This is the image listening class.  
The original RosImageView just plainly crashes the phone, and the edited one shows only one picture before the memory gets full.  
The correct way to display images is to use this patch, which I did: `https://github.com/damonkohler/rosjava/issues/141`
