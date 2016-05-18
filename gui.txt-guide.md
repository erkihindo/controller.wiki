# Example build  
For my app, I use this [build](https://github.com/erkihindo/controller/blob/master/src/main/res/raw/gui.txt).

# How it works  
The code goes through the file line by line.  
It's divided into 4 parts: objects and the 3 PubSub types.
The syntax starts with the parent type name (inputs:/listener:/...).  In them, the first character is a Tab(\t).  
The primary line comes first -> for example, for inputs its `-type:`. Then come the details of the primary attribute, like size or xy location.

## inputs  
Here are all the objects that you want to show on your controller, where they are, how big they are, and (for a few) what is their range.
Here are all the object names and what you can do with them: [inputs](https://github.com/erkihindo/controller/wiki/inputs).  

## listener  
You can define 1 listener, because you need to bind it to a RosTextView and I've created only one currently. If you want and you can, of course you can add more.  
Because it needs a RosTextView, it can be given the xy command to move the text box.   
Here are all the messages you can receive currently: [listener messages]()

## publishers
Here you can define as many publishers as you wish. You can also define what topic the publish to(`-topic:`), what is it's message type(`msg_type:`) and with what data you wish to fill it.  
Firstly here are the currently added message types which can be sent: [types]()