In this wiki, we will walk through the integration of AppWarp Lua SDK with a simple Corona chat application. 

**Project Setup and Running**

* Follow [these steps](http://appwarp.shephertz.com/game-development-center/Using-AppHQ/) and get your key pair and a room id.
* Download the [chat sample](https://github.com/shephertz/AppWarpLua/tree/master/Samples/Chat) code from our git repo.
* Copy the AppWarp folder from the latest version and put it in the Sample's folder. It should look like this <br>
![Folder Structure](https://dl.dropboxusercontent.com/u/61084350/LuaChatDir.png)
<br>
* Edit main.lua and replace the keys and roomid where indicated with the values you got from AppHq dashboard
* Load the Sample in Corona Simulator and verify that it loads without any errors

**Code Highlights**
We use Corona storyboard to design the application in two scenes. The first scene connects to appwarp cloud and joins the chat room. The seconds scene has the chat UI for sending some fixed messages (no keyboard) and viewing the last message received. The UI is basic but illustrates how to use the AppWarp apis to build a simple chat application.

