* [**AppWarp Request/Response/Notify SDK model**](Basic-Concepts#requestresponsesubscription-model)

Before going through the below API reference, it is recommended to take a quick look at SDK model link above.

* [**WarpClient APIs**](AS3-API-Reference#warpclient-apis)
* [**WarpClient Events**](AS3-API-Reference#warpclient-events)
* [**WarpClient Listeners**](AS3-API-Reference#warpclient-listeners)
* [**WarpClient Event Result Codes**](AS3-API-Reference#warpclient-event-result-codes)

## WarpClient APIs
* [initialize](AS3-API-Reference#initialize)
* [getInstance](AS3-API-Reference#getinstance)
* [connect](AS3-API-Reference#connect)
* [disconnect](AS3-API-Reference#disconnect)
* [joinLobby](AS3-API-Reference#joinlobby)
* [leaveLobby](AS3-API-Reference#leavelobby) 
* [subscribeLobby](AS3-API-Reference#subscribelobby)
* [unsubscribeLobby](AS3-API-Reference#unsubscribelobby)
* [joinRoom](AS3-API-Reference#joinroom)
* [joinRoomWithNUser](AS3-API-Reference#joinroomwithnuser)
* [joinRoomWithProperties](AS3-API-Reference#joinroomwithproperties)
* [leaveRoom](AS3-API-Reference#leaveroom)
* [createRoom](AS3-API-Reference#createroom)
* [deleteRoom](AS3-API-Reference#deleteroom)
* [subscribeRoom](AS3-API-Reference#subscriberoom)
* [unsubscribeRoom](AS3-API-Reference#unsubscriberoom)
* [sendChat](AS3-API-Reference#sendchat)
* [sendUpdatePeers](AS3-API-Reference#sendupdatePeers)
* [getLiveRoomInfo](AS3-API-Reference#getliveroominfo)
* [getLiveUserInfo](AS3-API-Reference#getliveuserinfo)
* [getLiveLobbyInfo](AS3-API-Reference#getlivelobbyinfo)
* [setCustomUserData](AS3-API-Reference#setcustomuserdata)
* [setCustomRoomData](AS3-API-Reference#setcustomroomdata)
* [updateRoomProperties](AS3-API-Reference#updateroomproperties)
* [getOnlineUsers](AS3-API-Reference#getonlineusers)
* [getAllRooms](AS3-API-Reference#getallrooms)
* [getRoomWithNUser](AS3-API-Reference#getroomwithnuser)
* [getRoomWithProperties](AS3-API-Reference#getroomwithproperties)
* [setZoneRequestListener](AS3-API-Reference#setzonerequestlistener)
* [setRoomRequestListener](AS3-API-Reference#setroomrequestlistener)
* [setLobbyRequestListener](AS3-API-Reference#setlobbyrequestlistener)
* [setNotificationListener](AS3-API-Reference#setnotificationlistener)
* [setConnectionRequestListener](AS3-API-Reference#setconnectionrequestlistener)
* [setUpdateRequestListener](AS3-API-Reference#setupdaterequestlistener)
* [setChatRequestListener](AS3-API-Reference#setchatrequestlistener)

###initialize
```as3
   public static function initialize(apiKey:String, secretKey:String):void;
```
Initializes the singleton instance of WarpClient with the developer credentials. This has to be called only once during the lifetime of the application. It is required before you can call any other API.

**Parameters**

```
apiKey - The Application key given when the application was created.
secretKey - The secret key corresponding to the application key given when the application was created.
```

**Returns**

`void`

###getInstance
```as3
   public static function getInstance():WarpClient
```
Gets the Singleton instance of WarpClient

**Parameters**

**Returns**

`void`

###connect
```as3
  public function connect(username:String):void;
```
Sets up your connection with the AppWarp cloud server. The username passed in this method must be unique across all other concurrently connected users. If two users with the same name try to connect at the same time, then the last one will win and the older one will get disconnected. The result of the operation is provided in the onConnectDone callback of the [ConnectionRequestListener](AS3-API-Reference#connectionrequestlistener).

**Parameters**

`username - Username of the player`

**Returns**

`void`

###disconnect
```as3
    public function disconnect():void;
```
Disconnects the connection with the AppWarp server. The result for this request will be provided in the onDisConnectDone callback of the [ConnectionRequestListener](AS3-API-Reference#connectionrequestlistener).

**Parameters**

**Returns**

`void`

###joinLobby
```as3
   public function joinLobby():void;
```
Sends a join lobby request to the server. Result of the request is provided in the onJoinLobbyDone callback of the registered [LobbyRequestListener](AS3-API-Reference#lobbyrequestlistener) objects.

**Parameters**

**Returns**

`void`

###leaveLobby
```as3
    public function leaveLobby():void;
```
Sends a leave lobby request to the server. Result of the request is provided in the onLeaveLobbyDone callback of the registered [LobbyRequestListener](AS3-API-Reference#lobbyrequestlistener) objects.

**Parameters**

**Returns**

`void`

###subscribeLobby
```as3
    public function subscribeLobby():void;
```
Sends a subscribe lobby request to the server. Result of the request is provided in the onSubscribeLobbyDone callback of the registered [LobbyRequestListener](AS3-API-Reference#lobbyrequestlistener) objects. Users which have subscribed to the lobby receive chat events from other users in the lobby as well as join/leave notifications about all players to and fro the lobby and all the rooms. In addition, lobby subscribers get notifications when a new room is created or deleted. All these notification events are given in the registered [NotifyListener](AS3-API-Reference#notifylistener) objects.

**Parameters**

**Returns**

`void`

###unsubscribeLobby
```as3
    public function unsubscribeLobby():void;
```
Sends a unsubscribe lobby request to the server. Result of the request is provided in the onUnsubscribeLobbyDone callback of the [LobbyRequestListener](AS3-API-Reference#lobbyrequestlistener).

**Parameters**

**Returns**

`void`

###joinRoom
```as3
    public function joinRoom(roomId:String):void;
```
Sends a join room request to the server. Result of the request is provided in the onJoinRoomDone callback of the registered [RoomRequestListener](AS3-API-Reference#roomrequestlistener) objects. A user can only be joined in one location (room or lobby) at a time. If a user joins a room, it will automatically be removed from its current location.

**Parameters**

`roomId - Id of the room to be joined`

**Returns**

`void`

###joinRoomWithNUser
```as3
    public function joinRoomWithNUser(userCount:int):void;
```
Sends a join room request to the server with the condition that the room must have at least the given number of users. Result of the request is provided in the onJoinRoomDone callback of the registered [RoomRequestListener](AS3-API-Reference#roomrequestlistener). This is useful is supporting quick play modes.  

**Parameters**

`userCount- number of users in room to be joined`

**Returns**

`void`

###joinRoomWithProperties
```as3
    public function joinRoomWithProperties(tableProperties:Object):void;
```
Sends a join room request to the server with the condition that the room must have a matching set of property value pairs associated with it. This is useful in match making. Result of the request is provided in the onJoinRoomDone callback of the registered [RoomRequestListener](AS3-API-Reference#roomrequestlistener).  

**Parameters**

`tableProperties- properties of the room to be joined`

**Returns**

`void`

###leaveRoom
```as3
    public function leaveRoom(roomId:String):void;
```
Sends a leave room request to the server. Result of the request is provided in the onLeaveRoomDone callback of the registered [RoomRequestListener](AS3-API-Reference#roomrequestlistener).

**Parameters**

`roomId - Id of the room to be left`

**Returns**

`void`

###createRoom
```as3
    public function createRoom(name:String, owner:String, maxUsers:int, tableProperties:Object):void;
```
Sends a create room request to the server with the given meta data. Result of the request is provided in the onCreateRoomDone callback of the registered [ZoneRequestListener](AS3-API-Reference#zonerequestlistener) objects. If successful, this will create a dynamic room at the server. These rooms lifetime is limited till the time users are inside it. Read more about [Rooms here](Basic-Concepts#rooms).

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
```as3
    public function deleteRoom(roomId:String):void;
```
Sends a delete room request to the server. Result of the request is provided in the onDeleteRoomDone callback of the registered [ZoneRequestListener](AS3-API-Reference#zonerequestlistener) objects. Only dynamic rooms can be deleted through this API. Static rooms (created from AppHQ) can not be deleted through this. Read more about [Rooms here](Basic-Concepts#rooms).

**Parameters**

`roomId - Id of the room to be deleted`

**Returns**

`void`

###subscribeRoom
```as3
    public function subscribeRoom(roomId:String):void;
```
Sends a subscribe room request to the server. Result of the request is provided in the onSubscribeRoomDone callback of the registered [RoomRequestListener](AS3-API-Reference#roomrequestlistener) objects. Once subscribed, the client will receive all notifications from the room such as chat, update and property change events. In addition the client will also receive notifications when a user joins or leaves the subscribed room. These notifications are given in the registered [NotifyListener](AS3-API-Reference#notifylistener) objects.

**Parameters**

`roomId - Id of the room to be subscribed`

**Returns**

'void'

###unsubscribeRoom
```as3
    public function unsubscribeRoom(roomId:String):void;
```
Sends a unsubscribe room request to the server. Result of the request is provided in the onUnSubscribeRoomDone callback of the registered [RoomRequestListener](AS3-API-Reference#roomrequestlistener) objects.

**Parameters**

`roomId - Id of the room to be subscribed`

**Returns**

`void`

###sendChat
```as3
    public function sendChat(message:String):void;
```
Sends a chat message to the room (or lobby) in which the user is currently joined. Result of the request is provided in the onSendChatDone callback of the registered [ChatRequestListener](AS3-API-Reference#chatrequestlistener) objects. All users who are subscribed to the location in which the message is sent will get a onChatReceived event on their registered [NotifyListener](AS3-API-Reference#notifylistener) objects.

**Parameters**

`message - message to be send`

**Returns**

`void`

###sendupdatePeers
```as3
    public function sendUpdatePeers(update:ByteArray):void;
```
Sends a byte array update message to room in which the user is currently joined. Result of the request is provided in the onSendUpdateDone callback of the registered [UpdateRequestListener](AS3-API-Reference#updaterequestlistener) objects. All users who are subscribed to the room in which the update is sent will get a onUpdatePeersReceived event on their registered [NotifyListener](AS3-API-Reference#notifylistener) objects. This is useful if developers want to send their own binary encoded data across and is useful in minimizing the payload exchanged between the clients and AppWarp cloud server. The frequency at which these messages can be processed is not restricted by the server. However, the latency involved is largely determined by the client's bandwidth.

**Parameters**

`update - binary data to be send`

**Returns**

`void`

###getLiveRoomInfo
```as3
    public function getLiveRoomInfo(roomId:String):void;
```
Retrieves the live information of the given room from the server. Result is provided in the onGetLiveRoomInfoDone callback of the registered [RoomRequestListener](AS3-API-Reference#roomrequestlistener) objects. The information includes the names of the currently joined users, the rooms properties and any associated customData. This is useful in getting a snapshot of a rooms state. 

**Parameters**

`roomId - Id of the room`

**Returns**

`void`

###getLiveUserInfo
```as3
    public function getLiveUserInfo(username:String):void;
```
Retrieves the live information of the user from the server. Result is provided in the onGetLiveUserInfo callback of the registered [ZoneRequestListener](AS3-API-Reference#zonerequestlistener) objects. The information (if user is online) includes the current location of the user and any associated custom data. It is useful in building scenarios where you want to find if a users friends are online or not and then join their room if found online.

**Parameters**

`username - user who's information is requested`

**Returns**

`void`

###getLiveLobbyInfo
```as3
    public function getLiveLobbyInfo():void;
```
Retrieves live information of the lobby from the server. Result is provided in the onGetLiveLobbyInfo callback of the registered [LobbyRequestListener](AS3-API-Reference#lobbyrequestlistener) objects. The information returned includes the names of the users who are currently joined in the lobby.

**Parameters**

**Returns**

`void`

###setCustomUserData
```as3
    public function setCustomUserData(userName:String, customData:String):void;
```
Updates the custom data associated with the given user on the server (if the given user is online). Result is provided in the onSetCustomUserDataDone callback of the registered [ZoneRequestListener](AS3-API-Reference#zonerequestlistener) objects. It can be useful in setting status messages or avatar url's etc for online users.

**Parameters**

```
userName - user for whom custom data has to be update
customData - custom data that will be set for the user
```

**Returns**

`void`

###SetCustomRoomData

Updates the custom data associated with the given room on the server. The result is provided in the onSetCustomRoomDataDone callback of the registered [RoomRequestListener](AS3-API-Reference#roomrequestlistener) objects. It is recommended you use the room's properties where ever possible. Use this when you need to associate data with a room which can not be represented as key value pairs.

```as3
    public function SetCustomRoomData(roomId:String, customRoomData:String):void;
```

**Parameters**

```
roomId - Id of the room
customRoomData - custom data that will be set for the room
```

**Returns**

`void`

###updateRoomProperties
```as3
   public function updateRoomProperties(roomID:String, tableProperties:Object, removeArray:Array);
```
Updates the properties associated with the given room on the server. Result is provided in the onUpdatePropertyDone callback of the registered [RoomRequestListener](AS3-API-Reference#roomrequestlistener) objects. Properties which are not found on the server, will be added while properties which are already present will simply be updated with the new values. You can also specify the list of properties that you want to remove from the remove. This request (if successful) will also result in an onUserChangeRoomProperty notification on the registered [NotifyListener](AS3-API-Reference#notifylistener) objects to be triggered for all subscribed users of the room. 

**Parameters**

```
roomId - Id of the room
tableProperties - properties that will be set for the room
removeArray - properties that will be removed for the room
```

**Returns**

`void`

###getOnlineUsers
```as3
    public function getOnlineUsers():void;
```
Retrieves usernames of all the users connected (online) to the server. Result is provided in the onGetOnlineUsers callback of the registered [ZoneRequestListener](AS3-API-Reference#zonerequestlistener) objects.

**Parameters**

**Returns**

`void`

###getAllRooms
```as3
    public function getAllRooms():void;
```
Retrieves the room ids of all the rooms on the server. Result is provided in the onGetAllRoomsDone callback of the registered [ZoneRequestListener](AS3-API-Reference#zonerequestlistener) objects. To get a filtered list of rooms, use the [GetRoomWithNUser](AS3-API-Reference#getroomwithnuser) or [GetRoomWithProperties](AS3-API-Reference#getroomwithproperties) APIs.

**Parameters**

**Returns**

`void`

###getRoomWithNUser
```as3
    public function getRoomWithNUser(userCount:int):void;
```
Retrieves information of the rooms that contain at least _n_ users in them. Result is provided in the onGetMatchedRoomsDone callback of the registered [ZoneRequestListener](AS3-API-Reference#zonerequestlistener) objects. This is useful in building a filtered list of rooms.

**Parameters**

`userCount- number of users in room to be joined`

**Returns**

`void`

###getRoomWithProperties
```as3
    public function getRoomWithProperties(properties:Object):void;
```
Retrieves information of the room that contain properties which match with the given properties. Result is provided in the onGetMatchedRoomsDone callback of the registered [ZoneRequestListener](AS3-API-Reference#zonerequestlistener) objects. This is useful in building a filtered list of rooms.

**Parameters**

`properties- properties of the room to be joined`

**Returns**

`void`

###setZoneRequestListener
```as3
  public function setZoneRequestListener(listener:ZoneRequestListener):void;
```
Registers the given listener object to the list of objects on which callbacks will be invoked when a response from the server is received for zone level requests such as create/delete room or live user info requests. The object must implement the [ZoneRequestListener](AS3-API-Reference#zonerequestlistener) interface.

**Parameters**

``listener - method for listening to the request``

**Returns**

`void`

###setRoomRequestListener
```as3
   public function setRoomRequestListener(listener:RoomRequestListener):void;
```
Registers the given listener object to the list of objects on which callbacks will be invoked when a response from the server is received for requests pertaining to a room. The object must implement the [RoomRequestListener](AS3-API-Reference#roomrequestlistener) interface.

**Parameters**

``listener - method for listening to the request``

**Returns**

`void`

###setLobbyRequestListener
```as3
	public function setLobbyRequestListener(listener:LobbyRequestListener):void;
```
Registers the given listener object to the list of objects on which callbacks will be invoked when a response from the server is received for lobby level request. The object must implement the [LobbyRequestListener](AS3-API-Reference#lobbyrequestlistener) interface.

**Parameters**

``listener - method for listening to the request``

**Returns**

`void`

###setNotificationListener
```as3
  public function setNotificationListener(listener:NotificationListener):void;
```
Registers the given listener object to the list of objects on which callbacks will be invoked when a notification is received from the server from any subscribed location (room or lobby). The object must implement the [NotifyListener](AS3-API-Reference#notifylistener) interface.

**Parameters**

``listener - method for listening to the request``

**Returns**

`void`

###setConnectionRequestListener
```as3
   public function addConnectionRequestListener(listener:ConnectionRequestListener):void;
```
Registers the given listener object to the list of objects on which callbacks will be invoked when a response from the server is received for Connect and Disconnect APIs. The object must implement the [ConnectionRequestListener](AS3-API-Reference#connectionrequestlistener) interface.

**Parameters**

``listener - method for listening to the request``

**Returns**

`void`

###setUpdateRequestListener

Registers the given listener object to the list of objects on which callbacks will be invoked when a response from the server is received for a SendUpdatePeers request. The object must implement the [UpdateRequestListener](AS3-API-Reference#updaterequestlistener) interface.

```as3
    public function AddUpdateRequestListener(listener:UpdateRequestListener):void;
```


**Parameters**

``listener - listener object``

**Returns**

`void`

###setChatRequestListener

Registers the given listener object to the list of objects on which callbacks will be invoked when a response from the server is received for a SendChat request. The object must implement the [ChatRequestListener](AS3-API-Reference#chatrequestlistener) interface.

```
    public function AddChatRequestListener(listener:ChatRequestListener):void;
```

**Parameters**

``listener - listener object``

**Returns**

`void`

## WarpClient Events
* [AllRoomsEvent](AS3-API-Reference#allroomsevent)
* [AllUsersEvent](AS3-API-Reference#allusersevent)
* [ChatEvent](AS3-API-Reference#chatevent)
* [ConnectEvent](AS3-API-Reference#connectevent)
* [LiveRoomInfoEvent](AS3-API-Reference#liveroominfoevent)
* [LiveUserInfoEvent](AS3-API-Reference#liveuserinfoevent)
* [LobbyEvent](AS3-API-Reference#lobbyevent)
* [RoomEvent](AS3-API-Reference#roomevent)
* [UpdateEvent](AS3-API-Reference#updateevent)
* [MatchedRoomEvent](AS3-API-Reference#matchedroomevent)

###AllRoomsEvent

This event is raised in response to the getAllRooms request. It is passed in the registered ZoneRequestListener's onGetAllRoomsDone request. It exposes the following properties

* result:int - [Result](AS3-API-Reference#warpclient-event-result-codes) status of the request.
* list:Array - room id array of all the rooms.

```as3
	public class LiveResult
	{
		public var result:int;
		public var list:Array;
	}
```

###AllUsersEvent

This event is raised in response to the getOnlineUsers request. It is passed in the registered ZoneRequestListener's onGetOnlineUsersDone method. It exposes the following properties

* result:int - [Result](AS3-API-Reference#warpclient-event-result-codes) status of the request.
* list:Array - array of usernames for all the online users.

```as3
	public class LiveResult
	{
		public var result:int;
		public var list:Array;
	}
```

Represents an array of usernames for all the online users if the request is successful.

###ChatEvent

This event is raised when a chat notification is received from a subscribed location such as room or lobby. It is passed in registered NotifyListener's onChatReceived method. It exposes the following properties

* chat:String - The string message sent by the sender.
* sender:String - The sender of the message.
* locid:int - The id of the location in which the message was sent (eg: room id)
* isLocationLobby:Boolean - Is the location a room or lobby.

```as3
	public class Chat
	{
		public var chat:String;
		public var sender:String;
		public var locid:int;
		public var isLocationLobby:Boolean;
		public var result:int;
	}
```

###ConnectEvent

This event is raised in response to a connect request. It is passed in the registered ConnectionRequestListener's onConnectDone method. It exposes the following properties

* result:int - [Result](AS3-API-Reference#warpclient-event-result-codes) status of the request.

```as3
	result:int;
```

###LiveRoomInfoEvent

This event is raised in response to the getLiveRoomInfo or getLiveLobbyInfo request. It is passed in the registered RoomRequestListener's onGetLiveRoomInfoDone method and in the LobbyRequestListener's onGetLiveLobbyInfoDone method. It exposes the following properties

* users:Array - Array of usernames who are joined in the room
* customData:String - Custom data associated with the room
* properties:Object - Properties associated with the room (empty for lobby).
* room:Room - The static information structure of the room (or lobby).
* result:int - [Result](AS3-API-Reference#warpclient-event-result-codes) status of the request.

```as3
	public class LiveRoom
	{
		public var room:Room;
		public var customData:String;
		public var users:Array;
		public var properties:Object;
		public var result:int;
	}
```

###LiveUserInfoEvent

This event is raised in response to the getLiveUserInfo request. It is passed in the registered ZoneRequestListener's onGetLiverUserInfo request method. It exposes the following properties

* result:int - [Result](AS3-API-Reference#warpclient-event-result-codes) status of the request.
* locationID:String - The id of the location in which the user is present.
* name:String - The username of the user
* customData:String - The custom data associated with the user

```as3
	public class LiveUser
	{
		public var name:String;
		public var locationID:String;
		public var customData:String;
		public var result:int;
	}
```

###LobbyEvent

This event is raised in response to requests for join/leave/subscribe/unsubscribe lobby. It is passed in the corresponding methods of the registered LobbyRequestListener. It exposes the following properties.

* lobbyid:String - The id of the lobby. This is always 0 and is reserved for future if multi-lobby support is added.
* owner:String - The owner of the lobby.
* maxUsers:int - The max concurrent users allowed in the lobby.
* name:String - The name of the lobby.
* isPrimary:Boolean - Is the lobby the primary one. This is always true and is reserved for future if multi-lobby support is added.
* result:int - [Result](AS3-API-Reference#warpclient-event-result-codes) status of the request.

```as3
	public class Lobby
	{
		public var lobbyid:String;
		public var owner:String;
		public var maxUsers:int;
		public var name:String;
		public var isPrimary:Boolean;
		public var result:int;
	} 
```

###RoomEvent

This event is raised in response to requests for join/leave/subscribe/unsubscribe room. It is passed in the corresponding methods of the registered RoomRequestListener. It exposes the following properties.

* roomId:String - Unique id of a room. It is unique across all the rooms.
* owner:String - owner of the room (behavior and usage of this meta property is up to the developer)
* maxUsers:int - number of maximum users allowed in the room
* name:String - name of the room
* result:int - [Result](AS3-API-Reference#warpclient-event-result-codes) status of the request.

```as3
	public class Room
	{
		public var roomId:String;
		public var owner:String;
		public var maxUsers:int;
		public var name:String;
		public var result:int;
	}
```

###UpdateEvent

This event is raised when a updatePeers notification is received from a subscribed location such as room or lobby. It is passed in registered NotifyListener's onUpdatePeersReceived method. It exposes the following properties

* update:ByteArray - The byte array sent in the room.

```as3
	update:ByteArray;
```

###MatchedRoomEvent

This event is raised in response to requests for matchmaking request(getRoomwithNUsers/getRoomWithProperties). It is passed in the corresponding methods of the registered ZoneRequestListener. It exposes the following properties.

* result:int - [Result](AS3-API-Reference#warpclient-event-result-codes) status of the request.
* rooms:Array - Array RoomData objects representing each of the matched rooms.

```as3
	public class MatchedRooms
	{
		public var result:int;
		public var rooms:Array;
	}
```

## WarpClient Listeners
* [ConnectionRequestListener](AS3-API-Reference#connectionrequestlistener)
* [RoomRequestListener](AS3-API-Reference#roomrequestlistener)
* [ZoneRequestListener](AS3-API-Reference#zonerequestlistener)
* [LobbyRequestListener](AS3-API-Reference#lobbyrequestlistener)
* [UpdateRequestListener](AS3-API-Reference#updaterequestlistener)
* [ChatRequestListener](AS3-API-Reference#chatrequestlistener)
* [NotifyListener](AS3-API-Reference#notifylistener)

###ConnectionRequestListener
```as3
    /**
     * Invoked in response to a connect request.
     * @param event
     */
    public function onConnectDone(event:int):void;

    /**
     * Invoked in response to a disconnect request.
     * @param event
     */
    public function onDisconnectDone(event:int):void;

```

###RoomRequestListener
```as3
    /**
     * Invoked in response to a subscribeRoom request.
     * @param event
     */
    public function onSubscribeRoomDone(event:Room):void;
    /**
     * Invoked in response to a UnSubscribeRoom request.
     * @param event
     */
    public function onUnSubscribeRoomDone(event:Room):void;
    /**
     * Invoked in response to a joinRoom request.
     * @param event
     */
    public function onJoinRoomDone(event:Room):void;
    /**
     * Invoked in response to a leaveRoom request.
     * @param event
     */
    public function onLeaveRoomDone(event:Room):void;
    /**
     * Invoked in response to a getLiveRoomInfo request.
     * @param event
     */
    public function onGetLiveRoomInfoDone(event:LiveRoom):void;
    /**
     * Invoked in response to a setCustomRoomData request.
     * @param event
     */
    public function onSetCustomRoomDataDone(event:LiveRoom):void;
    /**
     * Invoked in response to add property to any room
     */
    public function onUpdatePropertyDone(event:LiveRoom):void;
```

###ZoneRequestListener
```as3
    /**
     * Invoked in response to a deleteRoom request.
     * @param event
     */
    public function onDeleteRoomDone(event:Room):void;
    /**
     * Invoked in response to a getAllRooms request.
     * @param event
     */
    public function onGetAllRoomsDone(event:LiveRoom):void;
    /**
     * Invoked in response to a createRoom request.
     * @param event
     */
    public function onCreateRoomDone(event:Room):void;
    /**
     * Invoked in response to a getOnlineUsers request.
     * @param event
     */
    public function onGetOnlineUsersDone(event:LiveResult):void;
    /**
     * Invoked in response to a getLiveUserInfo request.
     * @param event
     */
    public function onGetLiveUserInfoDone(event:LiveUser):void;
    /**
     * Invoked in response to a setCustomRoomData request.
     * @param event
     */
    public function onSetCustomUserDataDone(event:LiveUser):void;
    
     /**
     * Invoked in response to a getMatchMaking Rooms request.
     * @param event
     */
    public function onGetMatchedRoomsDone(event:MatchedRoom):void;
```

###LobbyRequestListener
```as3
    /**
     * Invoked in response to a joinLobby request.
     * @param event
     */
    public function onJoinLobbyDone(event:Lobby):void;
    /**
     * Invoked in response to a leaveLobby request.
     * @param event
     */
    public function onLeaveLobbyDone(event:Lobby):void;
    /**
     * Invoked in response to a subscribeLobby request.
     * @param event
     */
    public function onSubscribeLobbyDone(event:Lobby):void;
    /**
     * Invoked in response to a UnSubscribeLobby request.
     * @param event
     */
    public function onUnSubscribeLobbyDone(event:Lobby):void;
    /**
     * Invoked in response to a getLiveLobbyInfo request.
     * @param event
     */
    public function onGetLiveLobbyInfoDone(event:LiveLobby):void;
```

###UpdateRequestListener
```as3
    /**
     * Result of SendUpdatePeers request. The result value maps to a WarpResponseResultCode
     * @param result
     */
    public function onSendUpdateDone(result:int):void;
```

###ChatRequestListener
```as3
    /**
     * Result of SendChat request. The result value maps to a WarpResponseResultCode
     * @param result
     */
    public function onSendChatDone(result:int):void;
```

###NotifyListener
```as3
    /**
     * Invoked when a room is created. Lobby subscribers will receive this.
     * @param event
     */
    public function onRoomCreated(event:Room):void;
    /**
     * Invoked when a room is deleted. Lobby subscribers will receive this.
     * @param event
     */
    public function onRoomDestroyed(event:Room):void;
    /**
     * Invoked when a user leaves a room. Lobby and the concerned room subscribers 
     * will receive this.
     * @param event
     * @param username
     */
    public function onUserLeftRoom(event:Room, username:String):void;
    /**
     * Invoked when a user joins a room. Lobby and the concerned room subscribers 
     * will receive this.
     * @param event
     * @param username
     */
    public function onUserJoinedRoom(event:Room, username:String):void;

    /**
     * Invoked when a user leaves a lobby. Lobby subscribers will receive this.
     * @param event
     * @param username
     */
    public function onUserLeftLobby(event:Lobby, username:String):void;
    /**
     * Invoked when a user joins a lobby. Lobby subscribers will receive this.
     * @param event
     * @param username
     */
    public function onUserJoinedLobby(event:Lobby, username:String):void;    
    
    /**
     * Invoked when a joined user sends a chat. Rooms subscribers will receive this.
     * @param event
     */
    public function onChatReceived(event:Chat):void;
    /**
     * Invoked when a joined user sends a updatePeers request. Rooms subscribers 
     * will receive this.
     * @param update
     */
    public function onUpdatePeersReceived(update:ByteArray):void;
    /**
     * Invoked when a user change room property. Lobby and the concerned room subscribers 
     * will receive this.
     * @param event
     * @param username
	 * @param properties
     */
    public function onUserChangeRoomProperty(event:Room, username:String,properties:Object):void;
```

## WarpClient Event Result Codes
```as3
    public static const success:int = 0;
	public static const auth_error:int = 1;
	public static const resource_not_found:int = 2;
	public static const resource_moved:int = 3;
	public static const bad_request:int = 4;	
	public static const connection_error:int = 5;	
	public static const unknown_error:int = 6;
	public static const size_error:int = 7;
	public static const api_not_found:int = 8;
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

**API NOT FOUND**

This occurs if invalid API Key was used during initialization