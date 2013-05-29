Appwarp now updated with a new feature of match making.

### What is matchmaking:

This feature significantly enhances the usability of AppWarp as 
it allows the developers to easily support quick play modes 
and reduces the amount of time spent scanning for the desired game rooms.

* [Room properties](Match-Making-Basic-concept#room-properties)
* [Matchmaking on properties](Match-Making-Basic-concept#matchmaking-based-on-the-properties-of-a-room)
* [Matchmaking on user](Match-Making-Basic-concept#matchmaking-based-on-number-of-user-in-room)
* [Constraints](Match-Making-Basic-concept#constraints)


### Room properties
Properties are data associated with room in the form of key-value pair.
if user want to create a room for some specific purpose for example
User want to create room according to level 
so for this user can add properties to room by calling api on WarpClient

**updateRoomProperties**
```
    Hashtable<String, Object> properties = new HashTable<String, Object>();
    properties.add("level", "intermediate");
    WarpClient.updateRoomProperties(String roomID, Hashtable<String,Object> tableProperties, String[] removeArray)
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

**getRoomWithProperties**
```
    Hashtable<String, Object> properties = new HashTable<String, Object>();
    properties.add("level", "intermediate");
    WarpClint.getRoomWithProperties(properties);
```
Retrieves information of the room that contain specific properties from the server. Result is
provided in the onGetMatchedRoomsDone callback of the ZoneListener.

**Parameters**

`properties- properties of the room to be joined`

**Returns**

`void`


## Matchmaking based on the properties of a room

Before we use this match-making with properties we have to know what are properties.

Now you have created different rooms for specific purpose(e.g. level)
Now when a player logs in and you determine that it’s a intermediate level player, you will need to do the following:

**joinRoomWithProperties**
```
    Hashtable<String, Object> properties = new HashTable<String, Object>();
    properties.add("level", "intermediate");
    WarpClient.JoinRoomWithProperties(properties);
```
Sends a join room match making request to the server. Result of the request is provided in the onJoinRoomDone callback of the RoomListener

**Parameters**

`tableProperties- properties of the room to be joined`

**Returns**

`void`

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
```
    WarpClient.JoinRoomWithNUsers(userCount);
```
Sends a join room match making request to the server. Result of the request is provided in the onJoinRoomDone callback of the RoomListener

**Parameters**

`userCount- number of users in room to be joined`

**Returns**

`void`



or user want all room with matchmaking then:

**getRoomWithNUser**
```
    public void getRoomWithNUser(int userCount)
```
Retrieves information of the room that contain n user in it from the server. Result is
provided in the onGetMatchedRoomsDone callback of the ZoneListener.

**Parameters**

`userCount- number of users in room to be joined`

**Returns**

`void`



**Join Random Rooms**

if user want to join any random room then he have to call joinRoomWithProperites(null): we are putting properties null here so by this user will
join any room .

**Create Room with Properties**
If user want to add properties to room at the time of room creation then 
```
Warpclient.createRoom(String name, String owner, int maxUsers,Hashtable<String,Object> tableProperties)
tableProperties - properties of room for matchmaking (pass null if not required)
```



### constraints
* A room has property limit of 2048 bytes (calculated by consider properties as JsonObject)
so if user add more properties over this limit so he will get failure with WarpResponseCode  = 6 // size issue
* same rule applies on api to get room with matchmaking this also has limit for 1548 bytes

Reason: this is because if room has a very large amount of properties or if matchmaking call has a large no of room then all info will make this call slow
so for better user experience we put some constraints.
So define properties in accurate way by this you will get fast response.