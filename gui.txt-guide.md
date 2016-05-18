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