* [**AppWarp Request/Response/Notify SDK model**](Basic-Concepts#requestresponsesubscription-model)

Before going through the below API reference, it is recommended to take a quick look at SDK model link above. 

* [**WarpClient APIs**](Objective-C-API-Reference#warpclient-apis)
* [**WarpClient Events**](Objective-C-API-Reference#warpclient-events)
* [**WarpClient Listeners**](Objective-C-API-Reference#warpclient-listeners)
* [**WarpClient Event Result Codes**](Objective-C-API-Reference#warpclient-event-result-codes)

## WarpClient APIs
* [initWarp](Objective-C-API-Reference#initwarp)
* [connectWithUserName](Objective-C-API-Reference#connectwithusername)
* [disconnect](Objective-C-API-Reference#disconnect)
* [joinLobby](Objective-C-API-Reference#joinlobby)
* [leaveLobby](Objective-C-API-Reference#leavelobby) 
* [subscribeLobby](Objective-C-API-Reference#subscribelobby)
* [unsubscribeLobby](Reference#unsubscribelobby)
* [joinRoom](Objective-C-API-Reference#joinroom)
* [joinRoomWithNUser](Objective-C-API-Reference#joinroomwithnuser)
* [joinRoomWithProperties](Objective-C-API-Reference#joinroomwithproperties)
* [leaveRoom](Objective-C-API-Reference#leaveroom)
* [createRoom](Objective-C-API-Reference#createroom)
* [deleteRoom](Objective-C-API-Reference#deleteroom)
* [subscribeRoom](Objective-C-API-Reference#subscriberoom)
* [unsubscribeRoom](Objective-C-API-Reference#unsubscriberoom)
* [sendChat](Objective-C-API-Reference#sendchat)
* [sendUpdate](Objective-C-API-Reference#sendupdate)
* [getLiveRoomInfo](Objective-C-API-Reference#getliveroominfo)
* [getLiveUserInfo](Objective-C-API-Reference#getliveuserinfo)
* [getLiveLobbyInfo](Objective-C-API-Reference#getlivelobbyinfo)
* [setCustomUserData](Objective-C-API-Reference#setcustomuserdata)
* [setCustomRoomData](Objective-C-API-Reference#setcustomroomdata)
* [getOnlineUsers](Objective-C-API-Reference#getonlineusers)
* [getAllRooms](Objective-C-API-Reference#getallrooms)
* [getRoomWithNUser](Objective-C-API-Reference#getroomwithnuser)
* [getRoomWithProperties](Objective-C-API-Reference#getroomwithproperties)
* [updateRoom](Objective-C-API-Reference#updateroom)
* [addZoneRequestListener](Objective-C-API-Reference#addzonerequestlistener)
* [addRoomRequestListener](Objective-C-API-Reference#addroomrequestlistener)
* [addLobbyRequestListener](Objective-C-API-Reference#addlobbyrequestlistener)
* [addNotificationListener](Objective-C-API-Reference#addnotificationlistener)
* [addConnectionRequestListener](Objective-C-API-Reference#addconnectionrequestlistener)

###initWarp

Initializes the singleton instance of WarpClient with the developer credentials. This has to be called only once during the lifetime of the application. It is required before you can call any other API.
```
    +(void)initWarp:(NSString*)apiKey secretKey:(NSString*)secretKey
```


**Parameters**

```
apiKey - The Application key given when the application was created.
secretKey - The secret key corresponding to the application key given when the application was created.
```

**Returns**

`void`

###connectWithUserName

Sets up your connection with the AppWarp cloud server. The username passed in this method must be unique across all other concurrently connected users. If two users with the same name try to connect at the same time, then the last one will win and the older one will get disconnected. The result of the operation is provided in the onConnectDone callback of the [ConnectionRequestListener](Objective-C-API-Reference#connectionrequestlistener).
```
    -(void)connectWithUserName:(NSString*)userName
```


**Parameters**

`username - name of the player`

**Returns**

`void`

###disconnect

Disconnects the connection with the WARP server. The result for this request will be provided in the onDisconnectDone callback of the [ConnectionRequestListener](Objective-C-API-Reference#connectionrequestlistener).
```
    -(void)disconnect
```


**Parameters**

**Returns**

`void`

###joinLobby

Sends a join lobby request to the server. Result of the request is provided in the onJoinLobbyDone callback of the registered [LobbyRequestListener](Objective-C-API-Reference#lobbyrequestlistener) objects.

```
    -(void)joinLobby
```

**Parameters**

**Returns**

`void`

###leaveLobby
Sends a leave lobby request to the server. Result of the request is provided in the onLeaveLobbyDone callback of the registered [LobbyRequestListener](Objective-C-API-Reference#lobbyrequestlistener) objects.

```
    -(void)leaveLobby
```
**Parameters**

**Returns**

`void`

###subscribeLobby
```
    -(void)subscribeLobby
```
Sends a subscribe lobby request to the server. Result of the request is provided in the onSubscribeLobbyDone callback of the LobbyListener

**Parameters**

**Returns**

`void`

###unsubscribeLobby
```
    -(void)unsubscribeLobby
```
Sends a unsubscribe lobby request to the server. Result of the request is provided in the onUnsubscribeLobbyDone callback of the LobbyListener

**Parameters**

**Returns**

`void`

###joinRoom
```
    -(void)joinRoom:(NSString*)roomId
```
Sends a join room request to the server. Result of the request is provided in the onJoinRoomDone callback of the RoomListener

**Parameters**

`roomId - Id of the room to be joined`

**Returns**

`void`

###joinRoomWithNUser
```
    -(void)joinRoomWithNUser:(int) userCount
```
Sends a join room match making request to the server. Result of the request is provided in the onJoinRoomDone callback of the RoomListener

**Parameters**

`userCount- number of users in room to be joined`

**Returns**

`void`

###joinRoomWithProperties
```
    -(void)joinRoomWithProperties:(NSDictionary*)properties
```
Sends a join room match making request to the server. Result of the request is provided in the onJoinRoomDone callback of the RoomListener

**Parameters**

`properties- properties of the room to be joined`

**Returns**

`void`


###leaveRoom
```
    -(void)leaveRoom:(NSString*)roomId
```
Sends a leave room request to the server. Result of the request is provided in the onLeaveRoomDone callback of the RoomListener

**Parameters**

`roomId - Id of the room to be left`

**Returns**

`void`

###createRoom
```
    -(void)createRoomWithRoomName:(NSString*)roomName roomOwner:(NSString*)roomOwner maxUsers:(int)maxUsers
```
Sends a create room request to the server with the given parameters. Result of the request is provided in the onCreateRoomDone callback of the ZoneListener.

**Parameters**

```
roomName  - name of the room
roomOwner - administrator of the room
maxUsers  - number of maximum users allowed in the room
```

**Returns**

`void`

###deleteRoom
```
    -(void)deleteRoom:(NSString*)roomId
```
Sends a delete room request to the server. Result of the request is provided in the onDeleteRoomDone callback of the ZoneListener.

**Parameters**

`roomId - Id of the room to be deleted`

**Returns**

`void`

###subscribeRoom
```
    -(void)subscribeRoom:(NSString*)roomId
```
Sends a subscribe room request to the server. Result of the request is provided in the onSubscribeRoomDone callback of the RoomListener.

**Parameters**

`roomId - Id of the room to be subscribed`

**Returns**

###unsubscribeRoom
```
    -(void)unsubscribeRoom:(NSString*)roomId
```
Sends a unsubscribe room request to the server. Result of the request is provided in the onUnsubscribeRoomDone callback of the RoomListener.

**Parameters**

`roomId - Id of the room to be subscribed`

**Returns**

`void`

###sendChat
```
    -(void)sendChat:(NSString*)message
```
Sends a chat message to room in which the user is currently joined. Result of the request is provided in the onSendChatDone callback of the ChatListener

**Parameters**

`message - message to be send`

**Returns**

`void`

###sendUpdatePeers
```
    -(void)sendUpdatePeers:(NSData*)update
```
Sends a custom update message to room in which the user is currently joined. Result of the request is provided in the onSendUpdateDone callback of the UpdateListener.

**Parameters**

`update - data of type NSData to be sent`

**Returns**

`void`

###getLiveRoomInfo
```
    -(void)getLiveRoomInfo:(NSString*)roomId
```
Retrieves live information of the room from the server. Result is provided in the onGetLiveRoomInfo callback of the RoomListener.

**Parameters**

`roomId - Id of the room`

**Returns**

`void`

###getLiveUserInfo
```
    -(void)getLiveUserInfo:(NSString*)username
```
Retrieves live information of the user from the server. Result is provided in the onGetLiveUserInfo callback of the ZoneListener.

**Parameters**

`username - user who's information is requested`

**Returns**

`void`

###getLiveLobbyInfo
```
    -(void)getLiveLobbyInfo
```
Retrieves live information of the lobby from the server. Result is provided in the onGetLiveLobbyInfo callback of the LobbyListener.

**Parameters**

**Returns**

`void`

###setCustomUserData
```
    -(void)setCustomUserData:(NSString*)username customData:(NSString*)customData
```
Updates the custom data associated with the given user on the server. Result is provided in the onSetCustomUserDataDone callback of the ZoneListener.

**Parameters**

```
userName - user for whom custom data has to be updated
customData - custom data that will be set for the user
```

**Returns**

`void`

###setCustomRoomData
```
    -(void)setCustomRoomData:(NSString*)roomId customData:(NSString*)customData
```
Updates the custom data associated with the given room on the server. Result is provided in the onSetCustomRoomDataDone callback of the RoomListener.

**Parameters**

```
roomId - Id of the room
customRoomData - custom data that will be set for the room
```

**Returns**

`void`

###getOnlineUsers
```
    -(void)getOnlineUsers
```
Retrieves usernames of all the users connected to the server. Result is provided in the onGetOnlineUsers callback of the ZoneListener.

**Parameters**

**Returns**

`void`

###getAllRooms
```
    -(void)getAllRooms
```
Retrieves room ids of all the live rooms on the server. Result is provided in the onGetAllRoomsDone callback of the ZoneListener.

**Parameters**

**Returns**

`void`

###getRoomWithNUser
```
    -(void)getRoomWithNUser:(int) userCount
```
Retrieves information of the room that contain n user in it on the server. Result is provided in the onGetMatchedRoomsDone callback of the ZoneListener.

**Parameters**
```
userCount - number of users in room to be joined.
```
**Returns**

`void`

###getRoomWithProperties
```
    -(void)getRoomWithProperties:(NSDictionary*) properties
```
Retrieves information of the room that contain that contain specific properties on the server. Result is provided in the onGetMatchedRoomsDone callback of the ZoneListener.

**Parameters**
```
properties - properties of the room to be joined.
```
**Returns**

`void`

###updateRoom
```
    -(void)updateRoom:(NSString *)roomID  addProperties:(NSDictionary*)properties removeProperties:(NSArray*)propertiesKeyArray
```
Sends a update room properties request to the server. Result is provided in the onUpdatePropertyDone callback of the RoomListener.

**Parameters**
```
roomId - Id of the room
properties - properties that will be set for the room
propertiesKeyArray - properties that will be removed for the room
```
**Returns**

`void`


###addZoneRequestListener
```
    -(void)addZoneRequestListener:(id)zoneListener
```
add your listener object on which callbacks will be invoked when a response from the server is received for Zone level requests like create/deleteRoom, User requests etc.

**Parameters**

``zoneListener - instance of ZoneListener for listening to the request``

**Returns**

`void`

###addRoomRequestListener
```
    -(void)addRoomRequestListener:(id)roomListener
```
add your listener object on which callbacks will be invoked when a response from the server is received for Room requests like join/leaveRoom, subscribe/unsubscribeRoom and getLiveRoomInfo

**Parameters**

``roomListener - instance of RoomListener for listening to the request``

**Returns**

`void`

###addLobbyRequestListener
```
    -(void)addLobbyRequestListener:(id)lobbyListener
```
add your listener object on which callbacks will be invoked when a response from the server is received for Lobby requests like join/leaveLobby, subscribe/unsubscribeLobby and getLiveLobbyInfo

**Parameters**

``lobbyListener - instance of LobbyListener for listening to the request``

**Returns**

`void`

###addNotificationListener
```
    -(void)addNotificationListener:(id)notifyListener
```
add your listener object on which callbacks will be invoked when a notification is received from the server for any resource that has been subscribed to.

**Parameters**

``notifyListener - instance of NotificationListener for listening to the request``

**Returns**

`void`

###addConnectionRequestListener
```
    -(void)addConnectionRequestListener:(id)connectionListener
```
add your listener object on which callbacks will be invoked when a response from the server is received for connect, joinZone and disconnect APIs.

**Parameters**

``connectionListener - instance of ConnectionRequestListener for listening to the request``

**Returns**

`void`


## WarpClient Events
* [AllRoomsEvent](Objective-C-API-Reference#allroomsevent)
* [AllUsersEvent](Objective-C-API-Reference#allusersevent)
* [ChatEvent](Objective-C-API-Reference#chatevent)
* [ConnectEvent](Objective-C-API-Reference#connectevent)
* [LiveRoomInfoEvent](Objective-C-API-Reference#liveroominfoevent)
* [LiveUserInfoEvent](Objective-C-API-Reference#liveuserinfoevent)
* [LobbyData](Objective-C-API-Reference#lobbydata)
* [LobbyEvent](Objective-C-API-Reference#lobbyevent)
* [RoomEvent](Objective-C-API-Reference#roomevent)
* [RoomData](Objective-C-API-Reference#roomdata)
* [UpdateEvent](Objective-C-API-Reference#updateevent)
* [MatchedRoomEvent](Java-API-Reference#matchedroomevent)

###AllRoomsEvent

This event is raised in response to the getAllRooms request. It is passed in the registered ZoneRequestListener's onGetAllRoomsDone request. It exposes the following properties

```
Byte result
NSMutableArray *roomIds
```

###AllUsersEvent

This event is raised in response to the getOnlineUsers request. It is passed in the registered ZoneRequestListener's onGetOnlineUsersDone method. It exposes the following properties

```
Byte result
NSMutableArray* roomIds
```

Represents an array of usernames for all the online users if the request is successful.

###ChatEvent

This event is raised when a chat notification is received from a subscribed location such as room or lobby. It is passed in registered NotifyListener's onChatReceived method. It exposes the following properties

```
NSString* message
NSString* sender
NSString* locationId
bool isLocationLobby
```

###ConnectEvent

This event is raised in response to a connectWithUsername request. It is passed in the registered ConnectionRequestListener's onConnectDone method. It exposes the following properties

```
Byte result
```

###LiveRoomInfoEvent

This event is raised in response to the getLiveRoomInfo or getLiveLobbyInfo request. It is passed in the registered RoomRequestListener's onGetLiveRoomInfoDone method and in the LobbyRequestListener's onGetLiveLobbyInfoDone method. It exposes the following properties

```
NSMutableArray* joinedUsers
NSString* customData
Byte result
```

###LiveUserInfoEvent

This event is raised in response to the getLiveUserInfo request. It is passed in the registered ZoneRequestListener's onGetLiverUserInfo request method. It exposes the following properties

```
Byte result
NSString* locationId
NSString* name
NSString* customData
bool isLocationLobby
```

###LobbyData

This represents a construct for holding lobby information. It exposes the following properties

```
NSString* roomId
NSString* owner
int maxUsers
NSString* name
bool isPrimary
```

###LobbyEvent

This event is raised in response to requests for join/leave/subscribe/unsubscribe lobby. It is passed in the corresponding methods of the registered LobbyRequestListener. It exposes the following properties.

```
LobbyData* data
Byte result
```

###RoomData

This represents a construct for holding room information. It exposes the following properties

```
NSString* roomId
NSString* owner
int maxUsers
NSString* name
```

###RoomEvent

This event is raised in response to requests for join/leave/subscribe/unsubscribe room. It is passed in the corresponding methods of the registered RoomRequestListener. It exposes the following properties.

```
RoomData* data
Byte result
```

###UpdateEvent

This event is raised when a updatePeers notification is received from a subscribed location such as room or lobby. It is passed in registered NotifyListener's onUpdatePeersReceived method. It exposes the following properties

```
NSData* update
bool isUDP
```

###MatchedRoomEvent

This event is raised in response to requests for matchmaking request(getRoomwithNUsers/getRoomWithProperties). It is passed in the corresponding methods of the registered ZoneRequestListener. It exposes the following properties.

```
Byte result
NSArray *roomData
```

## WarpClient Listeners
* [ConnectionRequestListener](Objective-C-API-Reference#connectionrequestlistener)
* [RoomRequestListener](Objective-C-API-Reference#roomrequestlistener)
* [ZoneRequestListener](Objective-C-API-Reference#zonerequestlistener)
* [LobbyRequestListener](Objective-C-API-Reference#lobbyrequestlistener)
* [UpdateRequestListener](Objective-C-API-Reference#updaterequestlistener)
* [ChatRequestListener](Objective-C-API-Reference#chatrequestlistener)
* [NotifyListener](Objective-C-API-Reference#notifylistener)

###ConnectionRequestListener
```
    /**
     * Invoked in response to a connect request.
     * @param event
     */
    -(void)onConnectDone:(ConnectEvent*) event;

    /**
     * Invoked in response to a disconnect request.
     * @param event
     */
    -(void)onDisconnectDone:(ConnectEvent*) event;

```

###RoomRequestListener
```
   /**
    * Invoked in response to a subscribeRoom request.
    * @param event
    */
   -(void)onSubscribeRoomDone:(RoomEvent*)roomEvent;
  /**
   * Invoked in response to a UnSubscribeRoom request.
   * @param event
   */
  -(void)onUnSubscribeRoomDone:(RoomEvent*)roomEvent;
  /**
   * Invoked in response to a joinRoom request.
   * @param event
   */
  -(void)onJoinRoomDone:(RoomEvent*)roomEvent;
  /**
   * Invoked in response to a leaveRoom request.
   * @param event
   */
  -(void)onLeaveRoomDone:(RoomEvent*)roomEvent;
  /**
   * Invoked in response to a getLiveRoomInfo request.
   * @param event
   */
  -(void)onGetLiveRoomInfoDone:(LiveRoomInfoEvent*)event;
  /**
   * Invoked in response to a setCustomRoomData request.
   * @param event
   */
  -(void)onSetCustomRoomDataDone:(LiveRoomInfoEvent*)event;
  /** 
   * Invoked in response to add property to any room
   * @param event
   */
  -(void)onUpdatePropertyDone:(LiveRoomInfoEvent*)event;
```

###ZoneRequestListener
```
    /**
     * Invoked in response to a deleteRoom request.
     * @param event
     */
     -(void)onDeleteRoomDone:(RoomEvent*)roomEvent;
    /**
     * Invoked in response to a getAllRooms request.
     * @param event
     */
    -(void)onGetAllRoomsDone:(AllRoomsEvent*)event;
    /**
     * Invoked in response to a createRoom request.
     * @param event
     */
    -(void)onCreateRoomDone:(RoomEvent*)roomEvent;
    /**
     * Invoked in response to a getOnlineUsers request.
     * @param event
     */
    -(void)onGetOnlineUsersDone:(AllUsersEvent*)event;
    /**
     * Invoked in response to a getLiveUserInfo request.
     * @param event
     */
    -(void)onGetLiveUserInfoDone:(LiveUserInfoEvent*)event;
    /**
     * Invoked in response to a setCustomRoomData request.
     * @param event
     */
    -(void)onSetCustomUserDataDone:(LiveUserInfoEvent*)event;
    
     /**
     * Invoked in response to a getMatchMaking Rooms request.
     * @param event
     */
    -(void)onGetMatchedRoomsDone:(MatchedRoomsEvent*)event;
```

###LobbyRequestListener
```
    /**
     * Invoked in response to a joinLobby request.
     * @param event
     */
    -(void)onJoinLobbyDone:(LobbyEvent*)lobbyEvent;
    /**
     * Invoked in response to a leaveLobby request.
     * @param event
     */
    -(void)onLeaveLobbyDone:(LobbyEvent*)lobbyEvent;
    /**
     * Invoked in response to a subscribeLobby request.
     * @param event
     */
    -(void)onSubscribeLobbyDone:(LobbyEvent*)lobbyEvent;
    /**
     * Invoked in response to a UnSubscribeLobby request.
     * @param event
     */
    -(void)onUnSubscribeLobbyDone:(LobbyEvent*)lobbyEvent;
    /**
     * Invoked in response to a getLiveLobbyInfo request.
     * @param event
     */
    -(void)onGetLiveLobbyInfoDone:(LiveRoomInfoEvent*)event;
```

###UpdateRequestListener
```
    /**
     * Result of SendUpdatePeers request. The result value maps to a WarpResponseResultCode
     * @param result
     */
    -(void)onSendUpdatePeersDone:(Byte)result;
```

###ChatRequestListener
```
    /**
     * Result of SendChat request. The result value maps to a WarpResponseResultCode
     * @param result
     */
    -(void)onSendChatDone:(Byte)result;
```

###NotifyListener
```
    /**
     * Invoked when a room is created. Lobby subscribers will receive this.
     * @param event
     */
    -(void)onRoomCreated:(RoomData*)roomData;
    /**
     * Invoked when a room is deleted. Lobby subscribers will receive this.
     * @param event
     */
    -(void)onRoomDestroyed:(RoomData*)roomData;
    /**
     * Invoked when a user leaves a room. Lobby and the concerned room subscribers 
     * will receive this.
     * @param event
     * @param username
     */
    -(void)onUserLeftRoom:(RoomData*)roomData username:(NSString*)username;
    /**
     * Invoked when a user joins a room. Lobby and the concerned room subscribers 
     * will receive this.
     * @param event
     * @param username
     */
    -(void)onUserJoinedRoom:(RoomData*)roomData username:(NSString*)username;

    /**
     * Invoked when a user leaves a lobby. Lobby subscribers will receive this.
     * @param event
     * @param username
     */
    -(void)onUserLeftLobby:(LobbyData*)lobbyData username:(NSString*)username;
    /**
     * Invoked when a user joins a lobby. Lobby subscribers will receive this.
     * @param event
     * @param username
     */
    -(void)onUserJoinedLobby:(LobbyData*)lobbyData username:(NSString*)username;   
    
    /**
     * Invoked when a joined user sends a chat. Rooms subscribers will receive this.
     * @param event
     */
    -(void)onChatReceived:(ChatEvent*)chatEvent;
    /**
     * Invoked when a joined user sends a updatePeers request. Rooms subscribers 
     * will receive this.
     * @param event
     */
    -(void)onUpdatePeersReceived:(UpdateEvent*)updateEvent;
    /**
     * Invoked when a user change room property. Lobby and the concerned room subscribers 
     * will receive this.
     * @param event
     * @param username
     */
    -(void)onUserChangeRoomProperty:(RoomData*)event username:(NSString*)username properties:(NSDictionary*)properties;

```

## WarpClient Event Result Codes
```
    static const Byte SUCCESS = 0;    
    static const Byte AUTH_ERROR = 1;    
    static const Byte RESOURCE_NOT_FOUND = 2;    
    static const Byte RESOURCE_MOVED = 3;     
    static const Byte BAD_REQUEST = 4;
    static const Byte CONNECTION_ERR = 5;
    static const Byte UNKNOWN_ERROR = 6;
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