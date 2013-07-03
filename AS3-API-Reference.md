* [**AppWarp Request/Response/Notify SDK model**](Basic-Concepts#requestresponsesubscription-model)

Before going through the below API reference, it is recommended to take a quick look at SDK model link above.

* [**WarpClient APIs**](CPP-API-Reference#warpclient-apis)
* [**WarpClient Events**](CPP-API-Reference#warpclient-events)
* [**WarpClient Listeners**](CPP-API-Reference#warpclient-listeners)
* [**WarpClient Event Result Codes**](CPP-API-Reference#warpclient-event-result-codes)

## WarpClient APIs
* [initialize](CPP-API-Reference#initialize)
* [SetPollingMode](CPP-API-Reference#setpollingmode)
* [update](CPP-API-Reference#update)
* [connect](CPP-API-Reference#connect)
* [disconnect](CPP-API-Reference#disconnect)
* [joinLobby](CPP-API-Reference#joinlobby)
* [leaveLobby](CPP-API-Reference#leavelobby) 
* [subscribeLobby](CPP-API-Reference#subscribelobby)
* [unsubscribeLobby](CPP-API-Reference#unsubscribelobby)
* [joinRoom](CPP-API-Reference#joinroom)
* [joinRoomWithNUser](CPP-API-Reference#joinroomwithnuser)
* [joinRoomWithProperties](CPP-API-Reference#joinroomwithproperties)
* [leaveRoom](CPP-API-Reference#leaveroom)
* [createRoom](CPP-API-Reference#createroom)
* [deleteRoom](CPP-API-Reference#deleteroom)
* [subscribeRoom](CPP-API-Reference#subscriberoom)
* [unsubscribeRoom](CPP-API-Reference#unsubscriberoom)
* [sendChat](CPP-API-Reference#sendchat)
* [sendUpdatePeers](CPP-API-Reference#sendupdatePeers)
* [getLiveRoomInfo](CPP-API-Reference#getliveroominfo)
* [getLiveUserInfo](CPP-API-Reference#getliveuserinfo)
* [getLiveLobbyInfo](CPP-API-Reference#getlivelobbyinfo)
* [setCustomUserData](CPP-API-Reference#setcustomuserdata)
* [updateRoomProperties](CPP-API-Reference#updateroomproperties)
* [getOnlineUsers](CPP-API-Reference#getonlineusers)
* [getAllRooms](CPP-API-Reference#getallrooms)
* [getRoomWithNUser](CPP-API-Reference#getroomwithnuser)
* [getRoomWithProperties](CPP-API-Reference#getroomwithproperties)
* [setZoneRequestListener](CPP-API-Reference#setzonerequestlistener)
* [setRoomRequestListener](CPP-API-Reference#setroomrequestlistener)
* [setLobbyRequestListener](CPP-API-Reference#setlobbyrequestlistener)
* [setNotificationListener](CPP-API-Reference#setnotificationlistener)
* [setConnectionRequestListener](CPP-API-Reference#setconnectionrequestlistener)

###initialize
```c++
   static void initialize(std::string apiKey, std::string secretKey);
```
Initializes the singleton instance of WarpClient with the developer credentials

**Parameters**

```
apiKey - The Application key given when the application was created.
secretKey - The secret key corresponding to the application key given when the application was created.
```

**Returns**

`void`

###SetPollingMode
```c++
  void SetPollingMode(bool mode);
```
You can either run AppWarp in a separate thread or in main thread. If you want to run it in main thread then you have to Set Polling Mode to true. By default, this is set to true. If you are running AppWarp in main thread then, you have to call Update() function at-least once in your game loop.

**Parameters**

`mode - True / False `

**Returns**

`void`

###Update
```c++
  void Update();
```
Call this function at least once in your game loop if you have set polling mode to true. By, default polling mode is set to true. This function will check if there's any update from the AppWarp server.

**Parameters**

**Returns**

`void`

###connect
```c++
  void connect(std::string username);
```
Initiates your connection with the WARP server. The result of the operation is provided in the onConnectDone callback of the ConnectionListener.

**Parameters**

`username - Username of the player`

**Returns**

`void`

###disconnect
```c++
    void disconnect();
```
Disconnects the connection with the WARP server. The result for this request will be provided in the onDisconnectDone callback of the ConnectionListener

**Parameters**

**Returns**

`void`

###joinLobby
```c++
   void joinLobby();
```
Sends a join lobby request to the server. Result of the request is provided in the onJoinLobbyDone callback of the LobbyListener

**Parameters**

**Returns**

`void`

###leaveLobby
```c++
    void leaveLobby();
```
Sends a leave lobby request to the server. Result of the request is provided in the onLeaveLobbyDone callback of the LobbyListener

**Parameters**

**Returns**

`void`

###subscribeLobby
```c++
    void subscribeLobby();
```
Sends a subscribe lobby request to the server. Result of the request is provided in the onSubscribeLobbyDone callback of the LobbyListener

**Parameters**

**Returns**

`void`

###unsubscribeLobby
```c++
    void unsubscribeLobby();
```
Sends a unsubscribe lobby request to the server. Result of the request is provided in the onUnsubscribeLobbyDone callback of the LobbyListener

**Parameters**

**Returns**

`void`

###joinRoom
```c++
    void joinRoom(std::string roomId);
```
Sends a join room request to the server. Result of the request is provided in the onJoinRoomDone callback of the RoomListener

**Parameters**

`roomId - Id of the room to be joined`

**Returns**

`void`

###joinRoomWithNUser
```c++
    void joinRoomWithNUser(int userCount);
```
Sends a join room match making request to the server. Result of the request is provided in the onJoinRoomDone callback of the RoomListener

**Parameters**

`userCount- number of users in room to be joined`

**Returns**

`void`

###joinRoomWithProperties
```c++
    void joinRoomWithProperties(std::map<std::string,std::string> tableProperties);
```
Sends a join room match making request to the server. Result of the request is provided in the onJoinRoomDone callback of the RoomListener

**Parameters**

`tableProperties- properties of the room to be joined`

**Returns**

`void`

###leaveRoom
```c++
    void leaveRoom(std::string roomId);
```
Sends a leave room request to the server. Result of the request is provided in the onLeaveRoomDone callback of the RoomListener

**Parameters**

`roomId - Id of the room to be left`

**Returns**

`void`

###createRoom
```c++
    void createRoom(std::string name, std::string owner, int maxUsers, std::map<std::string,std::string> tableProperties);
```
Sends a create room request to the server with the given parameters. Result of the request is provided in the onCreateRoomDone callback of the ZoneListener.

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
```c++
    void deleteRoom(std::tring roomId);
```
Sends a delete room request to the server. Result of the request is provided in the onDeleteRoomDone callback of the ZoneListener.

**Parameters**

`roomId - Id of the room to be deleted`

**Returns**

`void`

###subscribeRoom
```c++
    void subscribeRoom(std::string roomId);
```
Sends a subscribe room request to the server. Result of the request is provided in the onSubscribeRoomDone callback of the RoomListener.

**Parameters**

`roomId - Id of the room to be subscribed`

**Returns**

'void'

###unsubscribeRoom
```c++
    void unsubscribeRoom(std::string roomId);
```
Sends a unsubscribe room request to the server. Result of the request is provided in the onUnsubscribeRoomDone callback of the RoomListener.

**Parameters**

`roomId - Id of the room to be subscribed`

**Returns**

`void`

###sendChat
```c++
    void sendChat(std::string message);
```
Sends a chat message to room in which the user is currently joined. Result of the request is provided in the onSendChatDone callback of the ChatListener

**Parameters**

`message - message to be send`

**Returns**

`void`

###sendupdatePeers
```c++
    void sendUpdatePeers(byte* update, int updateLength);
```
Sends a custom update message to room in which the user is currently joined. Result of the request is provided in the onSendUpdateDone callback of the UpdateListener.

**Parameters**

`update - binary data to be send`

**Returns**

`void`

###getLiveRoomInfo
```c++
    void getLiveRoomInfo(std::string roomId);
```
Retrieves live information of the room from the server. Result is provided in the onGetLiveRoomInfo callback of the RoomListener.

**Parameters**

`roomId - Id of the room`

**Returns**

`void`

###getLiveUserInfo
```c++
    void getLiveUserInfo(std::string username);
```
Retrieves live information of the user from the server. Result is provided in the onGetLiveUserInfo callback of the ZoneListener.

**Parameters**

`username - user who's information is requested`

**Returns**

`void`

###getLiveLobbyInfo
```c++
    void getLiveLobbyInfo();
```
Retrieves live information of the lobby from the server. Result is provided in the onGetLiveLobbyInfo callback of the LobbyListener.

**Parameters**

**Returns**

`void`

###setCustomUserData
```c++
    void setCustomUserData(std::string userName, std::string customData);
```
Updates the custom data associated with the given user on the server. Result is provided in the onSetCustomUserDataDone callback of the ZoneListener.

**Parameters**

```
userName - user for whom custom data has to be update
customData - custom data that will be set for the user
```

**Returns**

`void`

###updateRoomProperties
```c++
   void updateRoomProperties(std::string roomID, std::map<std::string,std::string> tableProperties, std::vector<std::string> removeArray);
```
Updates the properties associated with the given room on the server. Result is provided in the onUpdatePropertyDone callback of the RoomListener.

**Parameters**

```
roomId - Id of the room
tableProperties - properties that will be set for the room
removeArray - properties that will be removed for the room
```

**Returns**

`void`

###getOnlineUsers
```c++
    void getOnlineUsers();
```
Retrieves usernames of all the users connected to the server. Result is provided in the onGetOnlineUsers callback of the ZoneListener.

**Parameters**

**Returns**

`void`

###getAllRooms
```c++
    void getAllRooms();
```
Retrieves room ids of all the live rooms on the server. Result is provided in the onGetAllRoomsDone callback of the ZoneListener.

**Parameters**

**Returns**

`void`

###getRoomWithNUser
```c++
    void getRoomWithNUser(int userCount);
```
Retrieves information of the room that contain n user in it from the server. Result is
provided in the onGetMatchedRoomsDone callback of the ZoneListener.

**Parameters**

`userCount- number of users in room to be joined`

**Returns**

`void`

###getRoomWithProperties
```c++
    void getRoomWithProperties(std::map<std::string,std::string> properties);
```
Retrieves information of the room that contain specific properties from the server. Result is
provided in the onGetMatchedRoomsDone callback of the ZoneListener.

**Parameters**

`properties- properties of the room to be joined`

**Returns**

`void`

###setZoneRequestListener
```c++
  void setZoneRequestListener(ZoneRequestListener *listener);
```
Set your listener object on which callbacks will be invoked when a response from the server is received for Zone level requests like create/deleteRoom, User requests etc.

**Parameters**

``listener - method for listening to the request``

**Returns**

`void`

###setRoomRequestListener
```c++
   void setRoomRequestListener(RoomRequestListener *listener);
```
Set your listener object on which callbacks will be invoked when a response from the server is received for Room requests like join/leaveRoom, subscribe/unsubscribeRoom and getLiveRoomInfo

**Parameters**

``listener - method for listening to the request``

**Returns**

`void`

###setLobbyRequestListener
```c++
void setLobbyRequestListener(LobbyRequestListener *listener);
```
Set your listener object on which callbacks will be invoked when a response from the server is received for Lobby requests like join/leaveLobby, subscribe/unsubscribeLobby and getLiveLobbyInfo

**Parameters**

``listener - method for listening to the request``

**Returns**

`void`

###setNotificationListener
```c++
  public void setNotificationListener(NotifyListener *listener);
```
add your listener object on which callbacks will be invoked when a notification is received from the server for any resource that has been subscribed to.

**Parameters**

``listener - method for listening to the request``

**Returns**

`void`

###setConnectionRequestListener
```c++
   void addConnectionRequestListener(ConnectionRequestListener *listener)
```
Set your listener object on which callbacks will be invoked when a response from the server is received for connect, joinZone and disconnect APIs.

**Parameters**

``listener - method for listening to the request``

**Returns**

`void`

## WarpClient Events
* [AllRoomsEvent](CPP-API-Reference#allroomsevent)
* [AllUsersEvent](CPP-API-Reference#allusersevent)
* [ChatEvent](CPP-API-Reference#chatevent)
* [ConnectEvent](CPP-API-Reference#connectevent)
* [LiveRoomInfoEvent](CPP-API-Reference#liveroominfoevent)
* [LiveUserInfoEvent](CPP-API-Reference#liveuserinfoevent)
* [LobbyEvent](CPP-API-Reference#lobbyevent)
* [RoomEvent](CPP-API-Reference#roomevent)
* [UpdateEvent](CPP-API-Reference#updateevent)
* [MatchedRoomEvent](CPP-API-Reference#matchedroomevent)

###AllRoomsEvent

This event is raised in response to the getAllRooms request. It is passed in the registered ZoneRequestListener's onGetAllRoomsDone request. It exposes the following properties

```c++
	struct liveresult_struct
	{
		int result;
		std::vector<std::string> list;
	};
	typedef liveresult_struct liveresult;
```

###AllUsersEvent

This event is raised in response to the getOnlineUsers request. It is passed in the registered ZoneRequestListener's onGetOnlineUsersDone method. It exposes the following properties

```c++
	struct liveresult_struct
	{
		int result;
		std::vector<std::string> list;
	};
	typedef liveresult_struct liveresult;
```

Represents an array of usernames for all the online users if the request is successful.

###ChatEvent

This event is raised when a chat notification is received from a subscribed location such as room or lobby. It is passed in registered NotifyListener's onChatReceived method. It exposes the following properties

```c++
	struct chat_struct
	{
		std::string chat;
		std::string sender;
		int locid;
		bool isLocationLobby;
		int result;
	};
	typedef chat_struct chat;
```

###ConnectEvent

This event is raised in response to a connect request. It is passed in the registered ConnectionRequestListener's onConnectDone method. It exposes the following properties

```c++
	int result
```

###LiveRoomInfoEvent

This event is raised in response to the getLiveRoomInfo or getLiveLobbyInfo request. It is passed in the registered RoomRequestListener's onGetLiveRoomInfoDone method and in the LobbyRequestListener's onGetLiveLobbyInfoDone method. It exposes the following properties

```c++
	struct liveroom_struct
	{
		room rm;
		std::string customData;
		std::vector<std::string> users;
		std::map<std::string, std::string> properties;
		int result;
	};
	typedef liveroom_struct liveroom;
```

###LiveUserInfoEvent

This event is raised in response to the getLiveUserInfo request. It is passed in the registered ZoneRequestListener's onGetLiverUserInfo request method. It exposes the following properties

```c++
	struct liveuser_struct
	{
		std::string name;
		std::string locationId;
		std::string customData;
		int result;
	};
	typedef liveuser_struct liveuser;
```

###LobbyEvent

This event is raised in response to requests for join/leave/subscribe/unsubscribe lobby. It is passed in the corresponding methods of the registered LobbyRequestListener. It exposes the following properties.

```c++
	struct lobby_struct
	{
		std::string lobbyid;
		std::string owner;
		int maxUsers;
		std::string name;
		bool isPrimary;
		int result;
	};
	typedef lobby_struct lobby; 
```

###RoomEvent

This event is raised in response to requests for join/leave/subscribe/unsubscribe room. It is passed in the corresponding methods of the registered RoomRequestListener. It exposes the following properties.

```c++
	struct room_struct
	{
		std::string roomId;
		std::string owner;
		int maxUsers;
		std::string name;
		int result;
	};
	typedef room_struct room; 
```

###UpdateEvent

This event is raised when a updatePeers notification is received from a subscribed location such as room or lobby. It is passed in registered NotifyListener's onUpdatePeersReceived method. It exposes the following properties

```c++
	AppWarp::byte update[]
	int len
```

###MatchedRoomEvent

This event is raised in response to requests for matchmaking request(getRoomwithNUsers/getRoomWithProperties). It is passed in the corresponding methods of the registered ZoneRequestListener. It exposes the following properties.

```c++
	struct matchedroom_struct
	{
		int result;
		std::vector<room> roomData;
	};
	typedef matchedroom_struct matchedroom;
```

## WarpClient Listeners
* [ConnectionRequestListener](CPP-API-Reference#connectionrequestlistener)
* [RoomRequestListener](CPP-API-Reference#roomrequestlistener)
* [ZoneRequestListener](CPP-API-Reference#zonerequestlistener)
* [LobbyRequestListener](CPP-API-Reference#lobbyrequestlistener)
* [UpdateRequestListener](CPP-API-Reference#updaterequestlistener)
* [ChatRequestListener](CPP-API-Reference#chatrequestlistener)
* [NotifyListener](CPP-API-Reference#notifylistener)

###ConnectionRequestListener
```c++
    /**
     * Invoked in response to a connect request.
     * @param event
     */
    public void onConnectDone(int event);

    /**
     * Invoked in response to a disconnect request.
     * @param event
     */
    public void onDisconnectDone(int event);

```

###RoomRequestListener
```c++
    /**
     * Invoked in response to a subscribeRoom request.
     * @param event
     */
    public void onSubscribeRoomDone(AppWarp::room event);
    /**
     * Invoked in response to a UnSubscribeRoom request.
     * @param event
     */
    public void onUnSubscribeRoomDone(AppWarp::room event);
    /**
     * Invoked in response to a joinRoom request.
     * @param event
     */
    public void onJoinRoomDone(AppWarp::room event);
    /**
     * Invoked in response to a leaveRoom request.
     * @param event
     */
    public void onLeaveRoomDone(AppWarp::room event);
    /**
     * Invoked in response to a getLiveRoomInfo request.
     * @param event
     */
    public void onGetLiveRoomInfoDone(AppWarp::liveroom event);
    /**
     * Invoked in response to a setCustomRoomData request.
     * @param event
     */
    public void onSetCustomRoomDataDone(AppWarp::liveroom event);
    /* TODO Added by saurav for match making
     * Invoked in response to add property to any room
     */
    public void onUpdatePropertyDone(AppWarp::liveroom event);
```

###ZoneRequestListener
```c++
    /**
     * Invoked in response to a deleteRoom request.
     * @param event
     */
    public void onDeleteRoomDone(AppWarp::room event);
    /**
     * Invoked in response to a getAllRooms request.
     * @param event
     */
    public void onGetAllRoomsDone(AppWarp::liveresult event);
    /**
     * Invoked in response to a createRoom request.
     * @param event
     */
    public void onCreateRoomDone(AppWarp::room event);
    /**
     * Invoked in response to a getOnlineUsers request.
     * @param event
     */
    public void onGetOnlineUsersDone(AppWarp::liveresult event);
    /**
     * Invoked in response to a getLiveUserInfo request.
     * @param event
     */
    public void onGetLiveUserInfoDone(AppWarp::liveuser event);
    /**
     * Invoked in response to a setCustomRoomData request.
     * @param event
     */
    public void onSetCustomUserDataDone(AppWarp::liveuser event);
    
     /**
     * Invoked in response to a getMatchMaking Rooms request.
     * @param event
     */
    public void onGetMatchedRoomsDone(AppWarp::matchedroom event);
```

###LobbyRequestListener
```c++
    /**
     * Invoked in response to a joinLobby request.
     * @param event
     */
    public void onJoinLobbyDone(AppWarp::lobby event);
    /**
     * Invoked in response to a leaveLobby request.
     * @param event
     */
    public void onLeaveLobbyDone(AppWarp::lobby event);
    /**
     * Invoked in response to a subscribeLobby request.
     * @param event
     */
    public void onSubscribeLobbyDone(AppWarp::lobby event);
    /**
     * Invoked in response to a UnSubscribeLobby request.
     * @param event
     */
    public void onUnSubscribeLobbyDone(AppWarp::lobby event);
    /**
     * Invoked in response to a getLiveLobbyInfo request.
     * @param event
     */
    public void onGetLiveLobbyInfoDone(AppWarp::livelobby event);
```

###UpdateRequestListener
```c++
    /**
     * Result of SendUpdatePeers request. The result value maps to a WarpResponseResultCode
     * @param result
     */
    public void onSendUpdateDone(int result);
```

###ChatRequestListener
```c++
    /**
     * Result of SendChat request. The result value maps to a WarpResponseResultCode
     * @param result
     */
    public void onSendChatDone(int result);
```

###NotifyListener
```c++
    /**
     * Invoked when a room is created. Lobby subscribers will receive this.
     * @param event
     */
    public void onRoomCreated(AppWarp::room event);
    /**
     * Invoked when a room is deleted. Lobby subscribers will receive this.
     * @param event
     */
    public void onRoomDestroyed(AppWarp::room event);
    /**
     * Invoked when a user leaves a room. Lobby and the concerned room subscribers 
     * will receive this.
     * @param event
     * @param username
     */
    public void onUserLeftRoom(AppWarp::room event, std::string username);
    /**
     * Invoked when a user joins a room. Lobby and the concerned room subscribers 
     * will receive this.
     * @param event
     * @param username
     */
    public void onUserJoinedRoom(AppWarp::room event, std::string username);

    /**
     * Invoked when a user leaves a lobby. Lobby subscribers will receive this.
     * @param event
     * @param username
     */
    public void onUserLeftLobby(AppWarp::lobby event, std::string username);
    /**
     * Invoked when a user joins a lobby. Lobby subscribers will receive this.
     * @param event
     * @param username
     */
    public void onUserJoinedLobby(AppWarp::lobby event, std::string username);    
    
    /**
     * Invoked when a joined user sends a chat. Rooms subscribers will receive this.
     * @param event
     */
    public void onChatReceived(AppWarp::chat event);
    /**
     * Invoked when a joined user sends a updatePeers request. Rooms subscribers 
     * will receive this.
     * @param update
	 * @param len
     */
    public void onUpdatePeersReceived(AppWarp::byte update[], int len);
    /**
     * Invoked when a user change room property. Lobby and the concerned room subscribers 
     * will receive this.
     * @param event
     * @param username
	 * @param properties
     */
    public void onUserChangeRoomProperty(AppWarp::room event, std::string username,std::map<std::string, std::string> properties);
```

## WarpClient Event Result Codes
```c++
    AppWarp::ResultCode::success = 0;
    AppWarp::ResultCode::auth_error = 1;
    AppWarp::ResultCode::resource_not_found = 2;
    AppWarp::ResultCode::resource_moved = 3;
    AppWarp::ResultCode::bad_request = 4;
    AppWarp::ResultCode::connection_error = 5;
    AppWarp::ResultCode::unknown_error = 6;
    AppWarp::ResultCode::size_error = 7;
    AppWarp::ResultCode::api_not_found = 8;	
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