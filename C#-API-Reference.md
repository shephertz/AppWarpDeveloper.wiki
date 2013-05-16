**The individual methods available from WarpClient have been explained below.**

* [Initialize](C%23-API-Reference#initialize)
* [Connect](C%23-API-Reference#connect)
* [Disconnect](C%23-API-Reference#disconnect)
* [JoinLobby](C%23-API-Reference#joinlobby)
* [LeaveLobby](C%23-API-Reference#leavelobby) 
* [SubscribeLobby](C%23-API-Reference#subscribelobby)
* [UnSubscribeLobby](C%23-API-Reference#unsubscribelobby)
* [JoinRoom](C%23-API-Reference#joinroom)
* [LeaveRoom](C%23-API-Reference#leaveroom)
* [CreateRoom](C%23-API-Reference#createroom)
* [DeleteRoom](C%23-API-Reference#deleteroom)
* [SubscribeRoom](C%23-API-Reference#subscriberoom)
* [UnSubscribeRoom](C%23-API-Reference#unsubscriberoom)
* [SendChat](C%23-API-Reference#sendchat)
* [SendUpdate](C%23-API-Reference#sendupdate)
* [GetLiveRoomInfo](C%23-API-Reference#getliveroominfo)
* [GetLiveUserInfo](C%23-API-Reference#getliveuserinfo)
* [GetLiveLobbyInfo](C%23-API-Reference#getlivelobbyinfo)
* [SetCustomUserData](C%23-API-Reference#setcustomuserdata)
* [SetCustomRoomData](C%23-API-Reference#setcustomroomdata)
* [GetOnlineUsers](C%23-API-Reference#getonlineusers)
* [GetAllRooms](C%23-API-Reference#getallrooms)
* [AddZoneRequestListener](C%23-API-Reference#addzonerequestlistener)
* [AddRoomRequestListener](C%23-API-Reference#addroomrequestlistener)
* [AddLobbyRequestListener](C%23-API-Reference#addlobbyrequestlistener)
* [AddNotificationListener](C%23-API-Reference#addnotificationlistener)
* [AddConnectionRequestListener](C%23-API-Reference#addconnectionrequestlistener)

#Initialize
```
    public static void Initialize(String apiKey, String privateKey)
```
Initializes the singleton instance of WarpClient with the developer credentials

**Parameters**

```
apiKey - The Application key given when the application was created.
secretKey - The secret key corresponding to the application key given when the application was created.
```

**Returns**

`void`

#Connect
```
    public void Connect(String username)
```
Initiates your Connection with the WARP server. The result of the operation is provided in the onConnectDone callback of the ConnectionListener.

**Parameters**

`username - name of the player`

**Returns**

`void`

#Disconnect
```
    public void Disconnect()
```
Disconnects the Connection with the WARP server. The result for this request will be provided in the onDisConnectDone callback of the ConnectionListener

**Parameters**

**Returns**

`void`


#JoinLobby
```
    public void JoinLobby()
```
Sends a join lobby request to the server. Result of the request is provided in the onJoinLobbyDone callback of the LobbyListener

**Parameters**

**Returns**

`void`

# LeaveLobby
```
    public void LeaveLobby()
```
Sends a leave lobby request to the server. Result of the request is provided in the onLeaveLobbyDone callback of the LobbyListener

**Parameters**

**Returns**

`void`

#SubscribeLobby
```
    public void SubscribeLobby()
```
Sends a subscribe lobby request to the server. Result of the request is provided in the onSubscribeLobbyDone callback of the LobbyListener

**Parameters**

**Returns**

`void`

#UnSubscribeLobby
```
    public void UnsubscribeLobby()
```
Sends a unsubscribe lobby request to the server. Result of the request is provided in the onUnsubscribeLobbyDone callback of the LobbyListener

**Parameters**

**Returns**

`void`

#JoinRoom
```
    public void JoinRoom(String roomId)
```
Sends a join room request to the server. Result of the request is provided in the onJoinRoomDone callback of the RoomListener

**Parameters**

`roomId - Id of the room to be joined`

**Returns**

`void`

#LeaveRoom
```
    public void LeaveRoom(String roomId)
```
Sends a leave room request to the server. Result of the request is provided in the onLeaveRoomDone callback of the RoomListener

**Parameters**

`roomId - Id of the room to be left`

**Returns**

`void`

#CreateRoom
```
    public void CreateRoom(String name, String owner, int maxUsers)
```
Sends a create room request to the server with the given parameters. Result of the request is provided in the onCreateRoomDone callback of the ZoneListener.

**Parameters**

```
name - name of the room
owner - administrator of the room
maxUsers - number of maximum users allowed in the room
```

**Returns**

`void`

#DeleteRoom
```
    public void DeleteRoom(String roomId)
```
Sends a delete room request to the server. Result of the request is provided in the onDeleteRoomDone callback of the ZoneListener.

**Parameters**

`roomId - Id of the room to be deleted`

**Returns**

`void`

#SubscribeRoom
```
    public void SubscribeRoom(String roomId)
```
Sends a subscribe room request to the server. Result of the request is provided in the onSubscribeRoomDone callback of the RoomListener.

**Parameters**

`roomId - Id of the room to be subscribed`

**Returns**

#UnSubscribeRoom
```
    public void UnSubscribeRoom(String roomId)
```
Sends a unsubscribe room request to the server. Result of the request is provided in the onUnSubscribeRoomDone callback of the RoomListener.

**Parameters**

`roomId - Id of the room to be subscribed`

**Returns**

`void`

#SendChat
```
    public void SendChat(String message)
```
Sends a chat message to room in which the user is currently joined. Result of the request is provided in the onSendChatDone callback of the ChatListener

**Parameters**

`message - message to be send`

**Returns**

`void`

#SendUpdate
```
    public void SendUpdate(byte[] update)
```
Sends a custom update message to room in which the user is currently joined. Result of the request is provided in the onSendUpdateDone callback of the UpdateListener.

**Parameters**

`update - binary data to be send`

**Returns**

`void`

#GetLiveRoomInfo
```
    public void GetLiveRoomInfo(String roomId)
```
Retrieves live information of the room from the server. Result is provided in the onGetLiveRoomInfo callback of the RoomListener.

**Parameters**

`roomId - Id of the room`

**Returns**

`void`

#GetLiveUserInfo
```
    public void GetLiveUserInfo(String username)
```
Retrieves live information of the user from the server. Result is provided in the onGetLiveUserInfo callback of the ZoneListener.

**Parameters**

`username - user who's information is requested`

**Returns**

`void`

#GetLiveLobbyInfo
```
    public void GetLiveLobbyInfo()
```
Retrieves live information of the lobby from the server. Result is provided in the onGetLiveLobbyInfo callback of the LobbyListener.

**Parameters**

**Returns**

`void`

#SetCustomUserData
```
    public void SetCustomUserData(String userName, String customData)
```
Updates the custom data associated with the given user on the server. Result is provided in the onSetCustomUserDataDone callback of the ZoneListener.

**Parameters**

```
userName - user for whom custom data has to be update
customData - custom data that will be set for the user
```

**Returns**

`void`

#SetCustomRoomData
```
    public void SetCustomRoomData(String roomId, String customRoomData)
```
Updates the custom data associated with the given room on the server. Result is provided in the onSetCustomRoomDataDone callback of the RoomListener.

**Parameters**

```
roomId - Id of the room
customRoomData - custom data that will be set for the room
```

**Returns**

`void`

#GetOnlineUsers
```
    public void GetOnlineUsers()
```
Retrieves usernames of all the users Connected to the server. Result is provided in the onGetOnlineUsers callback of the ZoneListener.

**Parameters**

**Returns**

`void`

#GetAllRooms
```
    public void GetAllRooms()
```
Retrieves room ids of all the live rooms on the server. Result is provided in the onGetAllRoomsDone callback of the ZoneListener.

**Parameters**

**Returns**

`void`

#AddZoneRequestListener
```
    public void AddZoneRequestListener(ZoneRequestListener listner)
```
add your listener object on which callbacks will be invoked when a response from the server is received for Zone level requests like create/deleteRoom, User requests etc.

**Parameters**

``listener - method for listening to the request``

**Returns**

`void`

#AddRoomRequestListener
```
    public void AddRoomRequestListener(RoomRequestListener listner)
```
add your listener object on which callbacks will be invoked when a response from the server is received for Room requests like join/leaveRoom, subscribe/UnSubscribeRoom and GetLiveRoomInfo

**Parameters**

``listener - method for listening to the request``

**Returns**

`void`

#AddLobbyRequestListener
```
    public void AddLobbyRequestListener(LobbyRequestListener listner)
```
add your listener object on which callbacks will be invoked when a response from the server is received for Lobby requests like join/leaveLobby, subscribe/unsubscribeLobby and GetLiveLobbyInfo

**Parameters**

``listener - method for listening to the request``

**Returns**

`void`

#AddNotificationListener
```
    public void AddNotificationListener(NotificationListener listner)
```
add your listener object on which callbacks will be invoked when a notification is received from the server for any resource that has been subscribed to.

**Parameters**

``listener - method for listening to the request``

**Returns**

`void`

#AddConnectionRequestListener
```
    public void AddConnectionRequestListener(ConnectionRequestListener listner)
```
add your listener object on which callbacks will be invoked when a response from the server is received for Connect, authenticate and DisConnect APIs.

**Parameters**

``listener - method for listening to the request``

**Returns**

`void`