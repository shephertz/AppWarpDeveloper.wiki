### What is matchmaking:

This feature significantly enhances the usability of AppWarp. It allows the developers to easily support quick play modes and reduces the amount of time spent scanning for the desired game rooms.

* [Room properties](Match-Making-Basic-concept#room-properties)
* [Matchmaking on properties](Match-Making-Basic-concept#matchmaking-based-on-the-properties-of-a-room)
* [Matchmaking on number of users](Match-Making-Basic-concept#matchmaking-based-on-number-of-user-in-room)
* [Constraints](Match-Making-Basic-concept#constraints)
* [Sample Code](Match-Making-Basic-concept#sample-code)

### Room properties
Properties are data associated with room in the form of key-value pair.
If user want to create a room for some specific purpose he can do it very easily with matchmaking methods. For example
user want to create room according to level and use it, for this user can add properties to a room by calling matchmaking methods on WarpClient.

**updateRoomProperties**

Updates the properties associated with the given room on the server. Result is provided in the onUpdatePropertyDone callback of the RoomListener. Notification is provided in onUserChangeRoomProperty callBack of the NotificationListener.
Following parameters are used in this method:

* **roomId** Id of the room.
* **tableProperties** Properties as key-value pair that will be set for the room.
* **removeArray** Properties that will be removed for the room
Note: If key are same in both tableProperties and removeArray , property will be updated with key-value pair of tableProperties.

* **Returns** `void`

**getRoomWithProperties**

Retrieves information of the room that contain specific properties from the server. Result is
provided in the onGetMatchedRoomsDone callback of the ZoneListener.
Parameter used is 

* **properties** Properties of the room to be joined.

* **Returns** `void`


**Create Room with Properties**

If user want to add properties to room at the time of room creation then we have following parameter in **createRoom** method:

* **tableProperties** Properties of room for matchmaking (pass null if not required)

## Matchmaking based on the properties of a room

Before we use this match-making with properties we have to know what are properties.

Now you have created different rooms for specific purpose(e.g. level)
Now when a player logs in and you determine that it’s a intermediate level player, you will need to use the following method:

**joinRoomWithProperties**

We can join that particular room with this method providing key-value pair in tableProperties parameter,key will be level and it's value will be intermediate.
If user want to join any random room then he have to provide tableProperties as null 

It sends a join room match making request to the server. Result of the request is provided in the onJoinRoomDone callback of the RoomListener

* **tableProperties** Properties of the room to be joined

* **Returns** `void`



## Matchmaking based on number of user in room

If you are developing a game and the game can only start once all n players have joined the game room. 
To support a quick-play mode in which users can immediately join a game with random players, you will need to do the following:

* Get a list of all rooms
* Get information of each room one by one
* For each room; check the number of players in the room.
* Continue till a room with n users is found.
* Join the room so that the room has n players now and the game can start.

This can be solved using a single match-making APIs call


**joinRoomWithNUser**

Sends a join room match making request to the server. Result of the request is provided in the onJoinRoomDone callback of the RoomListener

* **userCount** Number of users in room to be joined`

* **Returns** `void`

or user want all room with specific number if users

**getRoomWithNUser**

Retrieves information of the room that contain n user in it from the server. Result is
provided in the onGetMatchedRoomsDone callback of the ZoneListener.

* **userCount** Number of users in room to be joined`

* **Returns** `void`

### Constraints
* A room has property limit of 2048 bytes (calculated by consider properties as JsonObject)
If user add more properties over this limit, he will get failure with WarpResponseCode  = 7 // size issue
* Same rule applies on methods to get room with matchmaking this also has limit for 1548 bytes.

Reason: If room has a very large amount of properties or matchmaking call has a large no of rooms then all info will make this call slow. So for better user experience we put this constraints.
By defining properties in accurate way you will get fast response.


### Sample Code

We have added simple android application which illustrates the use of match making APIs. It can be similarly done for all other SDK flavors.
[View Code](https://github.com/shephertz/AppWarp_Android_SDK_JAR/tree/master/MatchMakingSample)