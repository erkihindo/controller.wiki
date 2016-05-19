cmake_minimum_required(VERSION 2.8.3)  
project(msgs)  


find_package(catkin REQUIRED COMPONENTS  
   roscpp  
   rospy  
   std_msgs  
   message_generation  
)  

add_message_files(  
  DIRECTORY msg  
  FILES Cmd.msg  
	Data.msg  
	Ball.msg  
	Goal.msg  
	ImageData.msg  
)  

generate_messages(  
	DEPENDENCIES  
  	std_msgs	  
)

catkin_package(  
	CATKIN_DEPENDS message_runtime  
)   
  
 include_directories(  
   ${catkin_INCLUDE_DIRS}  
 )   


catkin_package(  

)

