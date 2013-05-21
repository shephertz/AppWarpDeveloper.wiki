We will use the classic Tic Tac Toe Windows Phone game developed using AppWarp and App42 SDK together as an example.
Lets [browse through the source code](https://github.com/shephertz/Tutorials_WP_7_8) and walk through some of the key concepts in building this simple game.

First of all we add a Windows Phone Application project. It adds App.xaml and MainPage.xaml by default. We write one more xaml page JoinPage.xaml.

**Global Context**

GlobalContext.cs

1.  Keep a reference of the SDK singleton handy for later use.
```
public class GlobalContext
    {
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
    }
```

**User Home Activity**

JoinPage.xaml

1. This is Home page of Game.
2. User click on Join Game on this page and settings related to game are updated.

![Join Game Page](https://github.com/shephertz/Tutorials_WP_7_8/blob/master/TicTacToeAppWarp/Images/SampleWalk-Through/JoinGame.jpg)

3. It initializes the SDK with your applications credentials.
```
public JoinPage()
        {    
            InitializeComponent();

            // Initialize the SDK with your applications credentials that you received
            // after creating the app from http://apphq.shephertz.com
            WarpClient.initialize(GlobalContext.API_KEY, GlobalContext.SECRET_KEY);
            
            // Keep a reference of the SDK singleton handy for later use.
            GlobalContext.warpClient = WarpClient.GetInstance();
        }
```
4. Initiate the connection ,create and add listener objects to receive callback events for the APIs used.
```
private void joinButton_Click(object sender, RoutedEventArgs e)
        {
            if (string.IsNullOrWhiteSpace(txtUserName.Text))
                MessageBox.Show("Please Specifiy user name");
            else
            {
                // Initiate the connection
                // Create and add listener objects to receive callback events for the APIs used
                GlobalContext.conListenObj = new ConnectionListener(this);
                GlobalContext.roomReqListenerObj = new RoomReqListener(this);
                GlobalContext.warpClient.AddConnectionRequestListener(GlobalContext.conListenObj);
                GlobalContext.warpClient.AddRoomRequestListener(GlobalContext.roomReqListenerObj);
                GlobalContext.localUsername = txtUserName.Text;
                WarpClient.GetInstance().Connect(GlobalContext.localUsername);
            }
        }
```
5. In the last we move to Game Page (MainPage.xaml).
```
internal void moveToPlayScreen()
        {
            Dispatcher.BeginInvoke(() =>
            NavigationService.Navigate(new Uri("/MainPage.xaml", UriKind.RelativeOrAbsolute)));
        }
```

**Game Activity**

MainPage.xaml

1. It contains all Game logic like Game Initialization ,Game End ,Game Over and Winner Of Game. Game is played on this page.

**BasePage**

BasePage.cs

1. It exposes dependency properties for all settings that can be used in data binding by all xaml pages.


[View Source Code](https://github.com/shephertz/Tutorials_WP_7_8)