## Guide  
Firstly you have to create a folder, replace FOLDER with some nice name:  
> mkdir -p FOLDER/src/FOLDER  

Then go to FOLDER/src/FOLDER and copy paste CMakeLists.txt and package.xml, which I have in the [media folder](https://github.com/erkihindo/controller/tree/master/media).  Also copy a folder with the .msg files beside these files. My folder was named msg with some __.msg files inside.  
Open CMakeLists and change 2 things:  
1. PACKAGENAME -> your FOLDER name  
2. in the add_message_files change the FOLDERNAME to your folder, which holds the .msg and change the names after FILES. Remove my examples of Cmd.msg etc.  

Then open Package.xml and replace PACKAGENAME with the FOLDER name. Now all that is left is to create the .jar. Go to the first FOLDER location.  
> cd FOLDER  

The command `ls` shows `src`.   

> catkin_make  

The .jar will be created to the /devel/share/maven/org/ros/rosjava_messages/testmsg/0.0.0  
Then copy the .jar to your projects lib folder and import it by typing this to the build.gradle:  
`compile files('libs/FOLDERNAME.jar')`