Match making and properties significantly enhances the usability of AppWarp. It allows the developers to easily support quick play modes, add and update properties of rooms, and reduces the amount of time spent scanning for the desired game rooms.

* [Room properties](Match-Making-Basic-concept#room-properties)
* [Matchmaking on properties](Match-Making-Basic-concept#matchmaking-based-on-the-properties-of-a-room)
* [Matchmaking on number of users](Match-Making-Basic-concept#matchmaking-based-on-number-of-user-in-room)
* [Locking properties](Match-Making-Basic-concept#locking-properties)
* [Constraints](Match-Making-Basic-concept#constraints)
* [Sample Code](Match-Making-Basic-concept#sample-code)

### Room properties
Properties is a collection of data associated with a room in the form of key-value pairs.
If a user wants to create a room for a specific purpose or associate any meta data with it, he can specify this as a collection of properties. For example you want to create a room according to the user's level, then you would add  <"level","beginner"> as a property and pass that to the createRoom api. 

Once created, you can always add or update a room's properties as well.

**updateRoomProperties**

* **roomId** Id of the room.
* **tableProperties** Properties as key-value pair that will be set for the room.
* **removeArray** Properties that will be removed for the room

* **Returns** `void`

This API updates the properties associated with the given room on the server. The result is provided in the onUpdatePropertyDone callback of the RoomListener. All subscribed users will also receive a notification when this happens in the onUserChangeRoomProperty callBack of the NotificationListener.

## Matchmaking based on the properties of a room

To filter rooms based on properties, developers can use the following API.

**getRoomWithProperties**

* **properties** Properties of the room to be joined.

* **Returns** `void`

This retrieves information of all the rooms that contain the specified properties from the server. Result is provided in the onGetMatchedRoomsDone callback of the ZoneListener. It is useful in filtering rooms if your game can have a large number of game rooms.


Lets say your game has multiple rooms with different properties (e.g. level) Now when a player logs in and you want him to join any room with "intermediate" level, you will need to use the following method by adding <"level", "intermediate"> to the properties collection :

**joinRoomWithProperties**

* **tableProperties** Properties of the room to be joined

* **Returns** `void`

It sends a join room match making request to the server. Result of the request is provided in the onJoinRoomDone callback of the RoomListener

## Matchmaking based on number of user in room

Lets say you are developing a game and the game can only start once all _n_ players have joined the game room. To support a quick-play mode in which users can immediately join a game with random players and start playing, you will need to do the following:

* Get a list of all rooms
* Get information of each room one by one
* For each room; check the number of players in the room.
* Continue till a room with n users is found.
* Join the room so that the room has n players now and the game can start.

This can be solved using a single match-making APIs call

**joinRoomWithNUser**

* **userCount** Number of users in room to be joined`

* **Returns** `void`

Sends a join room match making request to the server with the criterion being that at least N users must be present in the room to be joined. Result of the request is provided in the onJoinRoomDone callback of the RoomListener or user want all room with specific number if users

**getRoomWithNUser**

* **userCount** Number of users in room to be joined`

* **Returns** `void`

Retrieves information of all the rooms that have at least N joined users. Result is provided in the onGetMatchedRoomsDone callback of the ZoneListener.

**joinRoomInRange**

* **minUsers** Number of minimum users in room to be joined`

* **maxUsers** Number of maximum users in room to be joined`

* **maxPreferred** flag to specify search priority for room to be joined`

* **Returns** `void`

Sends a join room match making request to the server with the criterion being that at least minUsers and atMost maxUsers must be present in the room to be joined. Result of the request is provided in the onJoinRoomDone callback of the RoomListener.

### Locking Properties

Appwarp gives developers APIs that allow a user to place a lock on a property. While a property is locked by a user, any other client request to update or lock that property will fail. Only users who are currently inside the room can lock it's properties. For locked properties there is a table in the room which maintain all locked properties and the lock owner's name. If a user leaves the room then the properties locked by that user are automatically unlocked. This is extremely useful in solving distributed synchronization issues.

Lets take an easy arbitration game example:

Rules are: every room has max n(4 here) users.
To play the game every user have to select an avatar.
If any user have selected an avatar no other user can select the same.
If any user leaves the room then his avatar is again available.

This problem can be easily solved using lock property concept of appwarp.

1. Create room with max four users.
2. Define four properties corresponding to the avatars.
3. User joins the room and is presented with the list of available avatars (unlocked properties).
3. If a user selects any avatar then lock this property for this user.
4. When a user leaves room then locked property by this user will automatically be unlocked.

API calls

**lockProperties**

* **properties** properties to be lock in joined room

* **Returns** `void`

Sends a lockProperties request to the server. Result of the request is provided in the onLockPropertiesDone callback of the RoomRequestListener.

**unlockProperties**

* **unlockProperties** key of properties to be unlock in room`

* **Returns** `void`

Sends a unlockProperties request to the server. Result of the request is provided in the onunlockPropertiesDone callback of the RoomRequestListener.

### Constraints
* A room has property limit of 2048 bytes (calculated by consider properties as a JsonObject) If the developers add more properties and exceeds this limit, it will result in a failure with 
WarpResponseCode  = 7 // size issue
* Same rule applies on methods to get room with matchmaking but this has limit for 1548 bytes.

Tip: Defining properties is important and should be clearly thought through while designing your game. If used in an accurate way you will get faster responses and be able to build more compelling match making logic.


### Sample Code

We have added simple android application which illustrates the use of match making APIs. It can be similarly done for all other SDK flavors.
[View Code](https://github.com/shephertz/AppWarp_Android_SDK_JAR/tree/master/MatchMakingSample)