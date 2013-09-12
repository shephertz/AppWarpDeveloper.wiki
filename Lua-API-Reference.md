Please go through the [getting started](Lua-Getting-Started) page before going through this complete API reference.

## WarpClient APIs
* [initialize](Lua-API-Reference#initialize)
* [connectWithUserName](Lua-API-Reference#connectwithusername)
* [disconnect](Lua-API-Reference#disconnect)
* [joinLobby](Lua-API-Reference#joinlobby)
* [leaveLobby](Lua-API-Reference#leavelobby) 
* [subscribeLobby](Lua-API-Reference#subscribelobby)
* [unsubscribeLobby](Lua-API-Reference#unsubscribelobby)
* [joinRoom](Lua-API-Reference#joinroom)
* [joinRoomInRange](Lua-API-Reference#joinroominrange)
* [joinRoomWithProperties](Lua-API-Reference#joinroomwithproperties)
* [leaveRoom](Lua-API-Reference#leaveroom)
* [createRoom](Lua-API-Reference#createroom)
* [deleteRoom](Lua-API-Reference#deleteroom)
* [subscribeRoom](Lua-API-Reference#subscriberoom)
* [unsubscribeRoom](Lua-API-Reference#unsubscriberoom)
* [sendChat](Lua-API-Reference#sendchat)
* [SendPrivateChat](Lua-API-Reference#sendprivatechat)
* [sendUpdatePeers](Lua-API-Reference#sendupdatepeers)
* [getLiveRoomInfo](Lua-API-Reference#getliveroominfo)
* [getLiveUserInfo](Lua-API-Reference#getliveuserinfo)
* [getLiveLobbyInfo](Lua-API-Reference#getlivelobbyinfo)
* [setCustomUserData](Lua-API-Reference#setcustomuserdata)
* [setCustomRoomData](Lua-API-Reference#setcustomroomdata)
* [updateRoomProperties](Lua-API-Reference#updateroomproperties)
* [lockProperties](Lua-API-Reference#lockproperties)
* [unlockProperties](Lua-API-Reference#unlockproperties)
* [getOnlineUsers](Lua-API-Reference#getonlineusers)
* [getAllRooms](Lua-API-Reference#getallrooms)
* [getRoomInRange](Lua-API-Reference#getroominrange)
* [getRoomWithProperties](Lua-API-Reference#getroomwithproperties)

###initialize
```javascript
   public static void initialize(String apiKey, String privateKey)
```
Initializes the singleton instance of WarpClient with the developer credentials

**Parameters**

```
apiKey - The Application key given when the application was created.
secretKey - The secret key corresponding to the application key given when the application was created.
```

**Returns**

`void`

###connectWithUserName
```javascript
  public void connectWithUserName(String username)
```
Sets up your connection with the AppWarp cloud server. The username passed in this method must be unique across all other concurrently connected users. If two users with the same name try to connect at the same time, then the last one will win and the older one will get disconnected. The result of the operation is provided in the onConnectDone callback of the [ConnectionRequestListener](Java-API-Reference#connectionrequestlistener).

**Parameters**

`username - Username of the player`

**Returns**

`void`

###disconnect
```javascript
    public void disconnect()
```
Disconnects the connection with the AppWarp server. The result for this request will be provided in the onDisConnectDone callback of the [ConnectionRequestListener](Java-API-Reference#connectionrequestlistener).

**Parameters**

**Returns**

`void`

###joinLobby
```javascript
   public void joinLobby()
```
Sends a join lobby request to the server. Result of the request is provided in the onJoinLobbyDone callback of the registered [LobbyRequestListener](Java-API-Reference#lobbyrequestlistener) objects.

**Parameters**

**Returns**

`void`

###leaveLobby
```javascript
    public void leaveLobby()
```
Sends a leave lobby request to the server. Result of the request is provided in the onLeaveLobbyDone callback of the registered [LobbyRequestListener](Java-API-Reference#lobbyrequestlistener) objects.

**Parameters**

**Returns**

`void`

###subscribeLobby
```javascript
    public void subscribeLobby()
```
Sends a subscribe lobby request to the server. Result of the request is provided in the onSubscribeLobbyDone callback of the registered [LobbyRequestListener](Java-API-Reference#lobbyrequestlistener) objects. Users which have subscribed to the lobby receive chat events from other users in the lobby as well as join/leave notifications about all players to and fro the lobby and all the rooms. In addition, lobby subscribers get notifications when a new room is created or deleted. All these notification events are given in the registered [NotifyListener](Java-API-Reference#notifylistener) objects.

**Parameters**

**Returns**

`void`

###unsubscribeLobby
```javascript
    public void unsubscribeLobby()
```
Sends a unsubscribe lobby request to the server. Result of the request is provided in the onUnsubscribeLobbyDone callback of the [LobbyRequestListener](Java-API-Reference#lobbyrequestlistener).

**Parameters**

**Returns**

`void`

###joinRoom
```javascript
    public void joinRoom(String roomId)
```
Sends a join room request to the server. Result of the request is provided in the onJoinRoomDone callback of the registered [RoomRequestListener](Java-API-Reference#roomrequestlistener) objects. A user can only be joined in one location (room or lobby) at a time. If a user joins a room, it will automatically be removed from its current location.


**Parameters**

`roomId - Id of the room to be joined`

**Returns**

`void`

###joinRoomInRange
```javascript
    public void joinRoomInRange(int minUesrs, int maxUesrs, boolean maxPreferred)
```
Sends a join room request to the server with the condition that the room must have at least minUsers and at Most maxUsers. Result of the request is provided in the onJoinRoomDone callback of the registered [RoomRequestListener](Java-API-Reference#roomrequestlistener). This is useful is supporting quick play modes.  

**Parameters**

`minUsers- number of minimum users in room to be joined`

`maxUsers- number of maximum users in room to be joined`

`maxPreferred- flag to specify search priority for room to be joined`

**Returns**

`void`

###joinRoomWithProperties
```javascript
    public void joinRoomWithProperties(Hashtable<String,Object> tableProperties)
```
Sends a join room request to the server with the condition that the room must have a matching set of property value pairs associated with it. This is useful in match making. Result of the request is provided in the onJoinRoomDone callback of the registered [RoomRequestListener](Java-API-Reference#roomrequestlistener). 

**Parameters**

`tableProperties- properties of the room to be joined`

**Returns**

`void`

###leaveRoom
```javascript
    public void leaveRoom(String roomId)
```
Sends a leave room request to the server. Result of the request is provided in the onLeaveRoomDone callback of the registered [RoomRequestListener](Java-API-Reference#roomrequestlistener).

**Parameters**

`roomId - Id of the room to be left`

**Returns**

`void`

###createRoom
```javascript
    public void createRoom(String name, String owner, int maxUsers,Hashtable<String,Object> tableProperties)
```
Sends a create room request to the server with the given meta data. Result of the request is provided in the onCreateRoomDone callback of the registered [ZoneRequestListener](Java-API-Reference#zonerequestlistener) objects. If successful, this will create a dynamic room at the server. These rooms lifetime is limited till the time users are inside it. Read more about [Rooms here](Basic-Concepts#rooms).

**Parameters**

```
name - name of the room
owner - administrator of the room
maxUsers - number of maximum users allowed in the room
tableProperties - properties of room for matchmaking (pass null if not required)
```

**Returns**

`void`

###deleteRoom
```javascript
    public void deleteRoom(String roomId)
```
Sends a delete room request to the server. Result of the request is provided in the onDeleteRoomDone callback of the registered [ZoneRequestListener](Java-API-Reference#zonerequestlistener) objects. Only dynamic rooms can be deleted through this API. Static rooms (created from AppHQ) can not be deleted through this. Read more about [Rooms here](Basic-Concepts#rooms).

**Parameters**

`roomId - Id of the room to be deleted`

**Returns**

`void`

###subscribeRoom
```javascript
    public void subscribeRoom(String roomId)
```
Sends a subscribe room request to the server. Result of the request is provided in the onSubscribeRoomDone callback of the registered [RoomRequestListener](Java-API-Reference#roomrequestlistener) objects. Once subscribed, the client will receive all notifications from the room such as chat, update and property change events. In addition the client will also receive notifications when a user joins or leaves the subscribed room. These notifications are given in the registered [NotifyListener](Java-API-Reference#notifylistener) objects.

**Parameters**

`roomId - Id of the room to be subscribed`

**Returns**

'void'

###unsubscribeRoom
```javascript
    public void unsubscribeRoom(String roomId)
```
Sends a unsubscribe room request to the server. Result of the request is provided in the onUnSubscribeRoomDone callback of the registered [RoomRequestListener](Java-API-Reference#roomrequestlistener) objects.

**Parameters**

`roomId - Id of the room to be subscribed`

**Returns**

`void`

###sendChat
```javascript
    public void sendChat(String message)
```
Sends a chat message to the room (or lobby) in which the user is currently joined. Result of the request is provided in the onSendChatDone callback of the registered [ChatRequestListener](Java-API-Reference#chatrequestlistener) objects. All users who are subscribed to the location in which the message is sent will get a onChatReceived event on their registered [NotifyListener](Java-API-Reference#notifylistener) objects.

**Parameters**

`message - message to be send`

**Returns**

`void`

###SendPrivateChat

Sends a private message to the given user if its online. Result of the request is provided in the onSendPrivateChatDone callback of the registered [ChatRequestListener](Java-API-Reference#chatrequestlistener) objects. The sender and receiver don't need to be in the same room or lobby for the private message to be delivered. This is useful in building invite/challenge friend like scenarios. If successful, the receiver will get a onPrivateChatReceived event on its registered [NotifyListener](Java-API-Reference#notifylistener) objects.

```
    public void sendPrivateChat(String username, String message)
```

**Parameters**

`username - recipient of the message`

`message - message to be send`

**Returns**

`void`

###sendUpdatePeers
```javascript
    public void sendUpdatePeers(byte[] update)
```
Sends a byte array update message to room in which the user is currently joined. Result of the request is provided in the onSendUpdateDone callback of the registered [UpdateRequestListener](Java-API-Reference#updaterequestlistener) objects. All users who are subscribed to the room in which the update is sent will get a onUpdatePeersReceived event on their registered [NotifyListener](Java-API-Reference#notifylistener) objects. This is useful if developers want to send their own binary encoded data across and is useful in minimizing the payload exchanged between the clients and AppWarp cloud server. The size of each message should be limited to 1000 bytes. The frequency at which these messages can be processed is not restricted by the server. However, the latency involved is largely determined by the client's bandwidth. The corresponding UDP flavor of this API is sendUdpUpdatePeers, which is unreliable and may not work over cellular data connections - hence no result callback should be expected from it. The behavior is otherwise similar.

**Parameters**

`update - binary data to be send`

**Returns**

`void`

###getLiveRoomInfo
```javascript
    public void getLiveRoomInfo(String roomId)
```
Retrieves the live information of the given room from the server. Result is provided in the onGetLiveRoomInfoDone callback of the registered [RoomRequestListener](Java-API-Reference#roomrequestlistener) objects. The information includes the names of the currently joined users, the rooms properties and any associated customData. This is useful in getting a snapshot of a rooms state. 

**Parameters**

`roomId - Id of the room`

**Returns**

`void`

###getLiveUserInfo
```javascript
    public void getLiveUserInfo(String username)
```
Retrieves the live information of the user from the server. Result is provided in the onGetLiveUserInfo callback of the registered [ZoneRequestListener](Java-API-Reference#zonerequestlistener) objects. The information (if user is online) includes the current location of the user and any associated custom data. It is useful in building scenarios where you want to find if a users friends are online or not and then join their room if found online.

**Parameters**

`username - user who's information is requested`

**Returns**

`void`

###getLiveLobbyInfo
```javascript
    public void getLiveLobbyInfo()
```
Retrieves live information of the lobby from the server. Result is provided in the onGetLiveLobbyInfo callback of the registered [LobbyRequestListener](Java-API-Reference#lobbyrequestlistener) objects. The information returned includes the names of the users who are currently joined in the lobby.

**Parameters**

**Returns**

`void`

###setCustomUserData
```javascript
    public void setCustomUserData(String userName, String customData)
```
Updates the custom data associated with the given user on the server (if the given user is online). Result is provided in the onSetCustomUserDataDone callback of the registered [ZoneRequestListener](Java-API-Reference#zonerequestlistener) objects. It can be useful in setting status messages or avatar url's etc for online users.

**Parameters**

```
userName - user for whom custom data has to be update
customData - custom data that will be set for the user
```

**Returns**

`void`

###setCustomRoomData

Updates the custom data associated with the given room on the server. The result is provided in the onSetCustomRoomDataDone callback of the registered [RoomRequestListener](Java-API-Reference#roomrequestlistener) objects. It is recommended you use the room's properties where ever possible. Use this when you need to associate data with a room which can not be represented as key value pairs.

```
    public void SetCustomRoomData(String roomId, String customRoomData)
```

**Parameters**

```
roomId - Id of the room
customRoomData - custom data that will be set for the room
```

**Returns**

`void`


###updateRoomProperties
```javascript
   public void updateRoomProperties(String roomID, Hashtable<String,Object> tableProperties, String[] removeArray)
```
Updates the properties associated with the given room on the server. Result is provided in the onUpdatePropertyDone callback of the registered [RoomRequestListener](Java-API-Reference#roomrequestlistener) objects. Properties which are not found on the server, will be added while properties which are already present will simply be updated with the new values. You can also specify the list of properties that you want to remove from the remove. Update property will fail if any other user has lock on same property that you are going to update or remove. This request (if successful) will also result in an onUserChangeRoomProperty notification on the registered [NotifyListener](Java-API-Reference#notifylistener) objects to be triggered for all subscribed users of the room. 


**Parameters**

```
roomId - Id of the room
tableProperties - properties that will be set for the room
removeArray - properties that will be removed for the room
```

**Returns**

`void`

###lockProperties
```javascript
   public void lockProperties(Hashtable<String,Object> tableProperties)
```
Lock the properties associated with the joined room on the server for requested user. Result is provided in the onLockPropertyDone callback of the registered [RoomRequestListener](Java-API-Reference#roomrequestlistener) objects. Lock properties will fail if any other user has lock on same property, otherwise property will be added in lockTable with owner name. This request (if successful) will also result in an onUserChangeRoomProperty notification on the registered [NotifyListener](Java-API-Reference#notifylistener) objects to be triggered for all subscribed users of the room. 


**Parameters**

```
lockProperties - properties to be lock for the room
```

**Returns**

`void`

###unlockProperties
```javascript
   public void lockProperties(String[] unlockProperties)
```
Unlock the properties associated with the joined room on the server for requested user. Result is provided in the onUnlockPropertyDone callback of the registered [RoomRequestListener](Java-API-Reference#roomrequestlistener) objects. Unlock properties will fail if any other user has lock on same property, otherwise property will be removed from lock table. This request (if successful) will also result in an onUserChangeRoomProperty notification on the registered [NotifyListener](Java-API-Reference#notifylistener) objects to be triggered for all subscribed users of the room. 


**Parameters**

```
unlockProperties - properties to be unlock for the room
```

**Returns**

`void`

###getOnlineUsers
```javascript
    public void getOnlineUsers()
```
Retrieves usernames of all the users connected (online) to the server. Result is provided in the onGetOnlineUsers callback of the registered [ZoneRequestListener](Java-API-Reference#zonerequestlistener) objects.

**Parameters**

**Returns**

`void`

###getAllRooms
```javascript
    public void getAllRooms()
```
Retrieves the room ids of all the rooms on the server. Result is provided in the onGetAllRoomsDone callback of the registered [ZoneRequestListener](Java-API-Reference#zonerequestlistener) objects. To get a filtered list of rooms, use the [GetRoomWithNUser](Java-API-Reference#getroomwithnuser) or [GetRoomWithProperties](Java-API-Reference#getroomwithproperties) APIs.

**Parameters**

**Returns**

`void`

###getRoomInRange
```javascript
    public void getRoomInRange(int minUsers, int maxUsers)
```
Retrieves information of the rooms that contain at least minUsers and at most maxUsers in them. Result is provided in the onGetMatchedRoomsDone callback of the registered [ZoneRequestListener](Java-API-Reference#zonerequestlistener) objects. This is useful in building a filtered list of rooms.

**Parameters**

`minUsers- number of minimun users in room to be joined`

`maxUsers- number of maximum users in room to be joined`

**Returns**

`void`


###getRoomWithProperties
```javascript
    public void getRoomWithProperties(Hashtable<String,Object> properties)
```
Retrieves information of the room that contain properties which match with the given properties. Result is provided in the onGetMatchedRoomsDone callback of the registered [ZoneRequestListener](Java-API-Reference#zonerequestlistener) objects. This is useful in building a filtered list of rooms.

**Parameters**

`properties- properties of the room to be joined`

**Returns**

`void`

###NotifyListener
```
    /**
     * Invoked when a room is created. Lobby subscribers will receive this.
     * @param event
     */
    public void onRoomCreated(RoomData event);
    /**
     * Invoked when a room is deleted. Lobby subscribers will receive this.
     * @param event
     */
    public void onRoomDestroyed(RoomData event);
    /**
     * Invoked when a user leaves a room. Lobby and the concerned room subscribers 
     * will receive this.
     * @param event
     * @param username
     */
    public void onUserLeftRoom(RoomData event, String username);
    /**
     * Invoked when a user joins a room. Lobby and the concerned room subscribers 
     * will receive this.
     * @param event
     * @param username
     */
    public void onUserJoinedRoom(RoomData event, String username);

    /**
     * Invoked when a user leaves a lobby. Lobby subscribers will receive this.
     * @param event
     * @param username
     */
    public void onUserLeftLobby(LobbyData event, String username);
    /**
     * Invoked when a user joins a lobby. Lobby subscribers will receive this.
     * @param event
     * @param username
     */
    public void onUserJoinedLobby(LobbyData event, String username);    
    /**
     * Invoked when a joined user sends a chat. Rooms subscribers will receive this.
     * @param event
     */
    public void onChatReceived(ChatEvent event);
    /**
     * Invoked when a private chat is received from the given sender.
     * @param sender
     * @param message
     */
    public void onPrivateChatReceived(String sender, String message);
    /**
     * Invoked when a updatePeers request is sent in one of the subscribed rooms.
     * @param event
     */ 
    public void onUpdatePeersReceived(UpdateEvent event);
    /**
     * Invoked when a user changes the properties of a subscribed room property. 
     * @param event
     * @param username
     * @param properties
     * @param lockProperties
     */
    public void onUserChangeRoomProperty(RoomData event, String username, Hashtable<String, Object> properties, Hashtable<String, String> lockProperties);
```

## WarpClient Event Result Codes
```java
    public static final byte SUCCESS = 0;    
    public static final byte AUTH_ERROR = 1;    
    public static final byte RESOURCE_NOT_FOUND = 2;    
    public static final byte RESOURCE_MOVED = 3;     
    public static final byte BAD_REQUEST = 4;
    public static final byte CONNECTION_ERROR = 5;
    public static final byte UNKNOWN_ERROR = 6;
    public static final byte RESULT_SIZE_ERROR = 7;
    public static final byte SUCCESS_RECOVERED = 8;
    public static final byte CONNECTION_ERROR_RECOVERABLE = 9;
```

**SUCCESS**

The request was successfully received and processed by the server.

**AUTH_ERROR**

The session id sent in the request was incorrect. This can happen if the client connects without 
initializing with the correct keys.

**RESOURCE_NOT_FOUND**

The resource for which the request was intended is not known to the server. For example a bad room id is given to a joinRoom request.

**RESOURCE_MOVED**

The resource for which the request was intended to has moved to a state where it can't process the request. For example, if a client sends a chat or updatePeers message and the connected user is not present in any room.

**UNKNOWN_ERROR**

This is an unexpected error. Retrying the request is recommended if this happens.

**BAD_REQUEST**

This occurs if the parameters passed to the request are invalid. For example if null or empty string is passed in the roomId parameter of a joinRoom request.

**CONNECTION_ERR**

This occurs if the underlying TCP connection with AppWarp cloud service got broken. The client will need to reconnect to the service and retry the operation. 

**SUCCESS_RECOVERED**

This indicates that the user connection has been successfully restored.

**CONNECTION_ERROR_RECOVERABLE**

This occurs if the underlying TCP connection with AppWarp cloud service got broken. But also indicates that it is possible to recover the connection if the application requires by calling the RecoverConnection API.