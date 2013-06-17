Match making and properties significantly enhances the usability of AppWarp. It allows the developers to easily support quick play modes, add and update properties of rooms, and reduces the amount of time spent scanning for the desired game rooms.

* [Room properties](Match-Making-Basic-concept#room-properties)
* [Matchmaking on properties](Match-Making-Basic-concept#matchmaking-based-on-the-properties-of-a-room)
* [Matchmaking on number of users](Match-Making-Basic-concept#matchmaking-based-on-number-of-user-in-room)
* [Constraints](Match-Making-Basic-concept#constraints)
* [Sample Code](Match-Making-Basic-concept#sample-code)

### Room properties
Properties is a collection of data associated with a room in the form of key-value pairs.
If a user want to create a room for some specific purpose he can specify this as a collection of properties. For example the user wants to create room according to his level and use it, then he would add  <"level","beginner"> as a property and pass that to the createRoom api. Users can add or update a room's properties as well.

**updateRoomProperties**

This API updates the properties associated with the given room on the server. The result is provided in the onUpdatePropertyDone callback of the RoomListener. All subscribed users will also receive a notification when this happens in the onUserChangeRoomProperty callBack of the NotificationListener.
Following parameters are used in this method:

* **roomId** Id of the room.
* **tableProperties** Properties as key-value pair that will be set for the room.
* **removeArray** Properties that will be removed for the room

* **Returns** `void`

To match rooms based on properties, developers can use the following API.

**getRoomWithProperties**

This retrieves information of all the rooms that contain the specified properties from the server. Result is
provided in the onGetMatchedRoomsDone callback of the ZoneListener. It is useful in filtering rooms.
Parameter used is 

* **properties** Properties of the room to be joined.

* **Returns** `void`


**Create Room with Properties**

As described above, if user want to add properties to room at the time of room creation then we have following parameter in **createRoom** method:

* **tableProperties** Properties of room for matchmaking (pass null if not required)

## Matchmaking based on the properties of a room

Lets say your app has created multiple different rooms for specific purpose (e.g. level) Now when a player logs in and you want him to join any room with intermediate level, you will need to use the following method by adding <"level", "intermediate"> to the properties collection :

**joinRoomWithProperties**

* **tableProperties** Properties of the room to be joined

* **Returns** `void`

Note* If user want to join any random room then he have to provide tableProperties as null 

It sends a join room match making request to the server. Result of the request is provided in the onJoinRoomDone callback of the RoomListener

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

Sends a join room match making request to the server with the criterion being that at least N users must be present in the room to be joined. Result of the request is provided in the onJoinRoomDone callback of the RoomListener

* **userCount** Number of users in room to be joined`

* **Returns** `void`

or user want all room with specific number if users

**getRoomWithNUser**

Retrieves information of all the rooms that have at least N joined users. Result is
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