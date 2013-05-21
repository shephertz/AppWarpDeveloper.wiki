We will use the classic Tic Tac Toe Windows Phone game developed using AppWarp and App42 SDK together as an example.
Lets [browse through the source code](https://github.com/shephertz/Tutorials_WP_7_8) and walk through some of the key concepts in building this simple game.

First of all we add a Windows Phone Application project.Which adds App.xaml and MainPage.xaml by default.We write one more xaml page JoinPage.xaml.

**MainPage.xaml** 

1. It contains all Game logic like Game Initialization ,Game End ,Game Over and Winner Logic. Game is played on this page.

**JoinPage.xaml**

1. This is first page of Game.
2. User click on join Game on this page and settings related to game are Updated.
3. It initializes the SDK with your applications credentials , initiate the connection ,create and add listener objects to receive callback events for the APIs used.
4. In the last we move to Game Page (MainPage.xaml).

