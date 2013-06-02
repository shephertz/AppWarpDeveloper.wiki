[**View Source**](https://github.com/shephertz/AppWarpUnity/tree/master/Sample)

To help you get started, we have created a sample project that illustrates how to get the pieces together and set up the basic code required. Complete source code for the sample is available in our Git Repo. Below are some of the relevant code snippets. To initialize the SDK. You need to pass in your Api key and Secret key.

```java
WarpClient.initialize(apiKey,secretKey);
```

Now create and add a Listener which implements the relevant WarpClient callback interfaces and connect with the server.

```java
Listener warpLayer = new Listener();
WarpClient.GetInstance().AddConnectionRequestListener(warpLayer);
WarpClient.GetInstance().AddNotificationListener(warpLayer);
WarpClient.GetInstance().AddRoomRequestListener(warpLayer);
```

Now simply call connect to establish your connection with the server.

```java
		// join with a unique name (current time stamp)
		username = System.DateTime.UtcNow.Ticks.ToString();
```

Once your connection is established and authenticated, you will simply join a room and subscribe it to receive its notifications. This is the room that you created from AppHQ (developer console).

```java
WarpClient.GetInstance().SubscribeRoom(appwarp.roomid);
WarpClient.GetInstance().JoinRoom(appwarp.roomid);
```

After you have joined the room, you can start sending your user’s coordinates to other users in the room. In this example we will use our Chat api to do that

```
string json = "{\\"x\\":\\""+transform.position.x+"\\",\\"y\\":\\""+transform.position.y+"\\",\\"z\\":\\""+transform.position.z+"\\"}";
WarpClient.GetInstance().SendChat(json);
```

Once the remote player also joins, you will start receiving messages from it. Handle them and move the cylinder representing it

```java	
public void onChatReceived (ChatEvent eventObj)
{
    Log(eventObj.getSender() + " sent " + eventObj.getMessage());
    SimpleJSON.JSONNode msg =  SimpleJSON.JSON.Parse(eventObj.getMessage());
    if(eventObj.getSender() != appwarp.username)
    {
        appwarp.movePlayer(msg["x"].AsFloat,msg["y"].AsFloat,msg["z"].AsFloat);
    }
}
```

And thats it! Simply build and run your Unity3D application on two different endpoints and you will be able to see each other’s endpoint movements in realtime (a simple white cylinder).