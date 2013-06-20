We will create Multiplayer Android Demo developed using AppWarp and andengine together as an example.

Lets <a href="https://github.com/shephertz/AppWarp_Android_SDK_JAR/tree/master/MultiplayerDemo" target="_blank">browse through the source code</a> and walkthrough some of the key concepts in building this simple game.

First add the following to your application manifest.

``<uses-permission android:name="android.permission.INTERNET"></uses-permission>``

**Constant.java**

To Run this sample code we need to replace api key and secret key in Constant.java

```java
    public static String apiKey = "<Your API Key Here>";
    public static String secretKey =  "<Your Secret Key Here>";
```

**MainActivity**

In this screen we initialize  warpclient the user using api key and secret key that we have defined in Constant.java.
```java
private void init(){
	WarpClient.initialize(Constants.apiKey, Constants.secretKey);
        try {
            theClient = WarpClient.getInstance();
        } catch (Exception ex) {
        	Utils.showToastAlert(this, "Exception in Initilization");
        }
    }
```

Once the warpclient is initialized, we go ahead and connect with AppWarp Cloud Service. In order to receive callback result from the connect operation, we need to add a connection request listener. We make the MainActivity class implement the ConnectionRequestListener and implement the methods.

```java
theClient.connectWithUserName(userName);
```

If we get a successful callback for this operation, we go ahead and enter the RoomlistActivity.

```java
	@Override
	public void onConnectDone(final ConnectEvent event) {
		runOnUiThread(new Runnable() {
			@Override
			public void run() {
				progressDialog.dismiss();
				if(event.getResult()==0){// go to room  list 
					Intent intent = new Intent(MainActivity.this, RoomlistActivity.class);
					startActivity(intent);
				}else{
					Utils.showToastAlert(MainActivity.this, "connection failed ");
				}
			}
		});
	}

	@Override
	public void onDisconnectDone(ConnectEvent event) {
		// TODO Handle error
	}
```

**RoomlistActivity**

This screen show room list to the user. Either to join a room with at least one player or to start a new game. If the user wants to join a running game, we fetch the list of all the rooms with at least one player using matchmaking request. 
If the user selects to start a new game, we create a room with the name given and the player will join that room.

**Join Existing Room**

```java
	theClient.getRoomWithNUser(1);// trying to get room with at least one user
```

The above code will send matchmaking request to server to finding a relevant room. To receive the callback for this, we need to add a zone request listener as this is a zone level request. We make the RoomlistActivity implement the zone request listener interface and itself as the listener.

```java
	@Override
	public void onGetMatchedRoomsDone(final MatchedRoomsEvent event) {
		runOnUiThread(new Runnable() {
			@Override
			public void run() {
				RoomData[] roomDataList = event.getRoomsData();
				if(roomDataList.length>0){
					roomlistAdapter.setData(roomDataList);
					listView.setAdapter(roomlistAdapter);
				}else{
					roomlistAdapter.clear();
				}
			}
		});
		
	}
```

**Join New Room**

To join new room we create a new room with defined properties. In this we are defining four location in room that we will user at the time of game play. This will simply create a new room with the name given by the user and specify maxUsers as 4 and the local user as the owner. The result of the request will be invoked on our zone request listener interface.

```java
	Hashtable<String, Object> properties = new Hashtable<String, Object>();
	properties.put("topLeft", "");
	properties.put("topRight", "");
	properties.put("bottomLeft", "");
	properties.put("bottomRight", "");
	theClient.createRoom(""+System.currentTimeMillis(), "owner", 4, properties);
```

Once the room created user can join that room or he can also join a existing room

```java
	theClient.joinRoom(roomId);
```

The result of the request will be invoked on our room request listener interface.

```java
	@Override
	public void onJoinRoomDone(final RoomEvent event) {
		runOnUiThread(new Runnable() {
			@Override
			public void run() {
				progressDialog.dismiss();
				Log.d("onJoinRoomDone", ""+event.getResult());
				if(event.getResult()==0){// Room created successfully
					goToGameScreen(event.getData().getId());
				}else{
					Utils.showToastAlert(RoomlistActivity.this, "Room joining failed");
				}
			}
		});
	}
```


**AndEngineTutorialActivity**

This screen represents SimpleBaseGameActivity(andengine). In this we have defined hashmap to maintain
online user those are playing same game. we initilize  andengine in **onCreateEngineOptions()** and load all resources used in game **onCreateResources()**

To handle all event in game we have used EventHandler.java which implement RoomRequestListener and 
NotifyListener to register all game event.

**sending update **

```java
	private void sendUpdateEvent(float xCord, float yCord){
		try{
			JSONObject object = new JSONObject();
			object.put("X", xCord+"");
			object.put("Y", yCord+"");
			theClient.sendChat(object.toString());
		}catch(Exception e){
			Log.d("sendUpdateEvent", e.getMessage());
		}
	}
```

above code send a chat event whose notification we receive in EventHandler.java

```java
	@Override
	public void onChatReceived(ChatEvent event) {
		String sender = event.getSender();
		if(sender.equals(Utils.userName)==false){// if not same user
			String message = event.getMessage();
			try{
				JSONObject object = new JSONObject(message);
				float xCord = Float.parseFloat(object.get("X")+"");
				float yCord = Float.parseFloat(object.get("Y")+"");
				gameScreen.updateMove(sender, xCord, yCord);
			}catch(Exception e){
				e.printStackTrace();
			}
		}
		
	}
```

If user select a fruit and the press on any corner where he has to put the fruit then we send updateRoomProperty Request in which we update the property whose key represent destination e.g.(topLeft)
and value is index of fruit.

```java
	private void updateProperty(String position, String objectType){
		Hashtable<String, Object> table = new Hashtable<String, Object>();
		table.put(position, objectType);
		theClient.updateRoomProperties(roomId, table, null);
	}
```

user get notification in EventHandler.java if user name is same as Local user then we doesn't update  UI
because this is already done with click but if this is remote user then we update UI with this new value 
of property.

```java
	@Override
	public void onUserChangeRoomProperty(RoomData roomData, String userName,Hashtable properties) {
		if(userName.equals(Utils.userName)){
			return;
		}
		Enumeration<String> keyEnum = properties.keys();
		while(keyEnum.hasMoreElements()){
			String key = keyEnum.nextElement();
			String value = properties.get(key).toString();
			int fruitId = Integer.parseInt(value);
			gameScreen.placeObject(fruitId, key, userName);
		}
	}
```

[**View Source Code**](https://github.com/shephertz/AppWarp_Android_SDK_JAR/tree/master/MultiplayerDemo)