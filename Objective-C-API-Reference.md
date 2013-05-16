**The individual methods available from WarpClient have been explained below.**

* [initWarp](Objective-C-API-Reference#initwarp)
* [connectWithUserName](Objective-C-API-Reference#connectwithusername)
* [disconnect](Objective-C-API-Reference#disconnect)
* [joinLobby](Objective-C-API-Reference#joinlobby)
* [leaveLobby](Objective-C-API-Reference#leavelobby) 
* [subscribeLobby](Objective-C-API-Reference#subscribelobby)
* [unsubscribeLobby](Reference#unsubscribelobby)
* [joinRoom](Objective-C-API-Reference#joinroom)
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
* [addZoneRequestListener](Objective-C-API-Reference#addzonerequestlistener)
* [addRoomRequestListener](Objective-C-API-Reference#addroomrequestlistener)
* [addLobbyRequestListener](Objective-C-API-Reference#addlobbyrequestlistener)
* [addNotificationListener](Objective-C-API-Reference#addnotificationlistener)
* [addConnectionRequestListener](Objective-C-API-Reference#addconnectionrequestlistener)

#initWarp
```
    +(void)initWarp:(NSString*)apiKey secretKey:(NSString*)secretKey
```
Initializes the singleton instance of WarpClient with the developer credentials

**Parameters**

```
apiKey - The Application key given when the application was created.
secretKey - The secret key corresponding to the application key given when the application was created.
```

**Returns**

`void`

#connectWithUserName
```
    -(void)connectWithUserName:(NSString*)userName
```
Initiates your connection with the WARP server and helps you to join the Warp Zone with the given user name. The result of the operation is provided in the onConnectDone callback of the ConnectionListener.

**Parameters**

`username - name of the player`

**Returns**

`void`

#disconnect
```
    -(void)disconnect
```
Disconnects the connection with the WARP server. The result for this request will be provided in the onDisconnectDone callback of the ConnectionListener.

**Parameters**

**Returns**

`void`

#joinLobby
```
    -(void)joinLobby
```
Sends a join lobby request to the server. Result of the request is provided in the onJoinLobbyDone callback of the LobbyListener

**Parameters**

**Returns**

`void`

# leaveLobby
```
    -(void)leaveLobby
```
Sends a leave lobby request to the server. Result of the request is provided in the onLeaveLobbyDone callback of the LobbyListener

**Parameters**

**Returns**

`void`

#subscribeLobby
```
    -(void)subscribeLobby
```
Sends a subscribe lobby request to the server. Result of the request is provided in the onSubscribeLobbyDone callback of the LobbyListener

**Parameters**

**Returns**

`void`

#unsubscribeLobby
```
    -(void)unsubscribeLobby
```
Sends a unsubscribe lobby request to the server. Result of the request is provided in the onUnsubscribeLobbyDone callback of the LobbyListener

**Parameters**

**Returns**

`void`

#joinRoom
```
    -(void)joinRoom:(NSString*)roomId
```
Sends a join room request to the server. Result of the request is provided in the onJoinRoomDone callback of the RoomListener

**Parameters**

`roomId - Id of the room to be joined`

**Returns**

`void`

#leaveRoom
```
    -(void)leaveRoom:(NSString*)roomId
```
Sends a leave room request to the server. Result of the request is provided in the onLeaveRoomDone callback of the RoomListener

**Parameters**

`roomId - Id of the room to be left`

**Returns**

`void`

#createRoom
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

#deleteRoom
```
    -(void)deleteRoom:(NSString*)roomId
```
Sends a delete room request to the server. Result of the request is provided in the onDeleteRoomDone callback of the ZoneListener.

**Parameters**

`roomId - Id of the room to be deleted`

**Returns**

`void`

#subscribeRoom
```
    -(void)subscribeRoom:(NSString*)roomId
```
Sends a subscribe room request to the server. Result of the request is provided in the onSubscribeRoomDone callback of the RoomListener.

**Parameters**

`roomId - Id of the room to be subscribed`

**Returns**

#unsubscribeRoom
```
    -(void)unsubscribeRoom:(NSString*)roomId
```
Sends a unsubscribe room request to the server. Result of the request is provided in the onUnsubscribeRoomDone callback of the RoomListener.

**Parameters**

`roomId - Id of the room to be subscribed`

**Returns**

`void`

#sendChat
```
    -(void)sendChat:(NSString*)message
```
Sends a chat message to room in which the user is currently joined. Result of the request is provided in the onSendChatDone callback of the ChatListener

**Parameters**

`message - message to be send`

**Returns**

`void`

#sendUpdatePeers
```
    -(void)sendUpdatePeers:(NSData*)update
```
Sends a custom update message to room in which the user is currently joined. Result of the request is provided in the onSendUpdateDone callback of the UpdateListener.

**Parameters**

`update - data of type NSData to be sent`

**Returns**

`void`

#getLiveRoomInfo
```
    -(void)getLiveRoomInfo:(NSString*)roomId
```
Retrieves live information of the room from the server. Result is provided in the onGetLiveRoomInfo callback of the RoomListener.

**Parameters**

`roomId - Id of the room`

**Returns**

`void`

#getLiveUserInfo
```
    -(void)getLiveUserInfo:(NSString*)username
```
Retrieves live information of the user from the server. Result is provided in the onGetLiveUserInfo callback of the ZoneListener.

**Parameters**

`username - user who's information is requested`

**Returns**

`void`

#getLiveLobbyInfo
```
    -(void)getLiveLobbyInfo
```
Retrieves live information of the lobby from the server. Result is provided in the onGetLiveLobbyInfo callback of the LobbyListener.

**Parameters**

**Returns**

`void`

#setCustomUserData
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

#setCustomRoomData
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

#getOnlineUsers
```
    -(void)getOnlineUsers
```
Retrieves usernames of all the users connected to the server. Result is provided in the onGetOnlineUsers callback of the ZoneListener.

**Parameters**

**Returns**

`void`

#getAllRooms
```
    -(void)getAllRooms
```
Retrieves room ids of all the live rooms on the server. Result is provided in the onGetAllRoomsDone callback of the ZoneListener.

**Parameters**

**Returns**

`void`

#addZoneRequestListener
```
    -(void)addZoneRequestListener:(id)zoneListener
```
add your listener object on which callbacks will be invoked when a response from the server is received for Zone level requests like create/deleteRoom, User requests etc.

**Parameters**

``zoneListener - instance of ZoneListener for listening to the request``

**Returns**

`void`

#addRoomRequestListener
```
    -(void)addRoomRequestListener:(id)roomListener
```
add your listener object on which callbacks will be invoked when a response from the server is received for Room requests like join/leaveRoom, subscribe/unsubscribeRoom and getLiveRoomInfo

**Parameters**

``roomListener - instance of RoomListener for listening to the request``

**Returns**

`void`

#addLobbyRequestListener
```
    -(void)addLobbyRequestListener:(id)lobbyListener
```
add your listener object on which callbacks will be invoked when a response from the server is received for Lobby requests like join/leaveLobby, subscribe/unsubscribeLobby and getLiveLobbyInfo

**Parameters**

``lobbyListener - instance of LobbyListener for listening to the request``

**Returns**

`void`

#addNotificationListener
```
    -(void)addNotificationListener:(id)notifyListener
```
add your listener object on which callbacks will be invoked when a notification is received from the server for any resource that has been subscribed to.

**Parameters**

``notifyListener - instance of NotificationListener for listening to the request``

**Returns**

`void`

#addConnectionRequestListener
```
    -(void)addConnectionRequestListener:(id)connectionListener
```
add your listener object on which callbacks will be invoked when a response from the server is received for connect, joinZone and disconnect APIs.

**Parameters**

``connectionListener - instance of ConnectionRequestListener for listening to the request``

**Returns**

`void`