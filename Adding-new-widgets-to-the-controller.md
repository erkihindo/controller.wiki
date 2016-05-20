# Let`s get started  
In this example I will add a new button to the project and make a field for it in the InputManager class. The order of business is: new button -> listener for it -> variable for it -> getting it to the message creation.  
https://developer.android.com/reference/android/widget/Button.html   

1. Open Android Studio.  
2. Open the controller project.  
3. Open the layout file in your Studio. Here it is in [Github](https://github.com/erkihindo/controller/blob/master/src/main/res/layout/main.xml).  
4. To add a button you can search the `<Button` object and copy paste it. Then change the id and remove the invisible command. Then you can add a margin command to change the position. Here is what it could look like:  
\<Button  
        android:id="@+id/button2"  
        android:layout_width="40sp"  
        android:layout_height="40sp"  
        android:layout_margin="50dp"/>  

5. Now that there is a new button you need a listener for it, which checks if the button has been pressed or not. To do that open for example [Controller](https://github.com/erkihindo/controller/blob/master/src/main/java/com/github/ros_java/android_ROS/controller/Controller.java).  
6. Time to add some code. Below the line `Timer timer;` Add the line  
`public Button button2;`  
Then in the `oneCreate(Bundle savedInstanceState) {` function, under the line `appsettings = new GuiReader(this);` add the line  
`defineButton2();`  
 It will turn red to show and error, press Alt+Enter to show solutions. It offers to create a method, and that is exactly what you want to choose.  
7. In the new void method, add the lines:  
` button2 = (Button) findViewById(R.id.button2);  `  
 `button2.setOnClickListener(new View.OnClickListener() {   `  
            `public void onClick(View v) {  `  
                `InputManager.button2Press = !InputManager.button2Press;  `  
           `}  `  
        `});`   
8. The button2Press will turn red. There isnt a boolean in InputManger named button2press yet, so press Alt+Enter and Enter again to create it and add a = false behind it so it will look like this:  
`public static boolean button2Press = false;`  

9. Now all that is left is to connect it to the [Publisherr](https://github.com/erkihindo/controller/blob/master/src/main/java/com/github/ros_java/android_ROS/controller/Publisherr.java). There are 2 ways of doing it.  

The first way: Define it as a thing you can call through the gui.txt.  
To do this you need to change at least one function in the InputManager class. Since the button has a boolean value we can define a boolean call. Look at the `public static boolean getBool(String request) {` method. To add the new boolean just add a new else if(){} with a call name for the boolean. This is how it could look like:  
`public static boolean getBool(String request) {`  
        `if(request.equals("rightJSup")) {`  
            `return rightJSup;`   
        `} else if(request.equals("leftJSup")) {`  
            `return leftJSup;`  
        `} else if(request.equals("enteredText")) {`  
            `return Boolean.parseBoolean(enteredText);`  
        `} else if(request.equals("buttonPress")) {`  
            `return buttonPress;`  
        `} else if(request.equals("NEWBUTTON")) {`  
            `return button2Press;`  
        `}`  
        `return Boolean.parseBoolean(request);`  
    `}`  
Now you can call it with your gui.txt file. Just write `data: NEWBUTTON`.  


The second way is forcing a message to use this boolean. This way it doesnt matter whats in your gui.txt  data line.  
Open Publisherr and your messageCreation method. Let's say you just want to send a boolean, more exactly the new button.  
Search the createBoolMessage method and change `msg.setData(InputManager.getBool(datas.get(0)));` to ` msg.setData(InputManager.button2Press);`. Now all you have to do is select the boolean msg type in gui: `msg_type: std_msgs/Bool` and it will be forced to send the button's boolean.