We will use the classic Tic Tac Toe Windows Phone game developed using AppWarp and App42 SDK together as an example.
Lets [browse through the source code](https://github.com/shephertz/Tutorials_WP_7_8) and walk through some of the key concepts in building this simple game.

First of all we add a Windows Phone Application project. It adds App.xaml and MainPage.xaml by default. We write one more xaml page JoinPage.xaml.

**Global Context**

1.  Keep a reference of the SDK singleton handy for later use.
```
        public static String localUsername;

        public static String API_KEY = "Put your API Key here";
        public static String SECRET_KEY = "Put your Secret Key here";

        // Game room id used in this tutorial. 
        // NOTE* replace with your room's id that you created from 
        // App HQ dashboard (http://apphq.shephertz.com).
        public static String GameRoomId = "1393219536";
        
        internal static bool PlayerIsFirst = false;

        public static WarpClient warpClient;
        public static ConnectionListener conListenObj;
        public static RoomReqListener roomReqListenerObj;
        public static NotificationListener notificationListenerObj;
```

**User Home Activity**

JoinPage.xaml

1. This is Home page of Game.
2. User click on join Game on this page and settings related to game are Updated.
3. It initializes the SDK with your applications credentials , initiate the connection ,create and add listener objects to receive callback events for the APIs used.
4. In the last we move to Game Page (MainPage.xaml).

**Game Activity**

MainPage.xaml

1. It contains all Game logic like Game Initialization ,Game End ,Game Over and Winner Logic. Game is played on this page.

**Basepage**

1. It exposes dependency properties for all settings that can be used in data binding by all xaml pages.


[View Source Code](https://github.com/shephertz/Tutorials_WP_7_8)