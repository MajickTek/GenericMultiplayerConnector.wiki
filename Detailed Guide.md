## Detailed Guide
An example application called [TestClient.java](https://bitbucket.org/SteveSmith16384/genericmultiplayerconnector/src/master/GenericMultiplayerClient/src/com/scs/gmc/exampleapp/TestClient.java?at=master&fileviewer=file-view-default) is in the source which shows the very simplist usage.  There is also a [Multiplayer Tetris](https://bitbucket.org/SteveSmith16384/genericmultiplayerconnector/src/master/GenericMultiplayerClient/src/com/scs/gmc/exampleapp/MultiplayerTetris.java?at=master&fileviewer=file-view-default) game included which utilises this library in a real game.

To use the client library:-

* Add the GMCClient.jar to your project.

* Implement the IGameClient interface in the most appropriate class in your game.

* Create a new instance of the ConnectorMain.class in your game.  This takes various parameters, including the player's name, server ip and port, the game code (so the server knows which clients are in the same game), the minimum number of players (so the server knows when to start the game) and and the maximum number of players.    (There is also a helpful class called StartGameOptions.java which has methods for bringing up a simple window for the player to input these details.)

* In your game, call the ConnectorMain.connect() method to make the network connection to the server.

* Call ConnectorMain.joinGame() to join the game.  The game will be created on the server if you are the first player of the game to connect.

* Your client should then wait until ConnectorMain.getGameStage() == GameStage.IN_PROGRESS.  This is the game stage at which enough players have connected.  You can now start playing your actual game proper.

* To communicate with other clients, use one of the ConnectorMain.send...() methods, for example "ConnectorMain.sendKeyValueDataByTCP(int code, int value);".  There are two version of each method, one using TCP and another using UDP.  TCP is slightly slower but guaranteed to arrive, while UDP is faster but not guaranteed to arrive (or arrive in the same order it was sent).

* Each of the send..() methods has a corresponding "receive" method, which is how clients are are informed of data being received.  These methods are defined in the IGameClient interface, e.g. method "keyValueReceivedByTCP()" is called when another client calls "sendKeyValueByTCP().  You can design your own simple protocol for what to do with the data; for example, you could send a key/value pair where the key is the code for a players current score, and the value is the score itself.  Other clients can then display this score on-screen.  

* All clients should periodically check the value of ConnectorMain.getGameStage().  If it has changed to GameStage.FINISHED, it means the game has finished, either because one player has won (see below), or all other players have either lost or disconnected.

* Once a game has finished, you can then either call ConnectorMain.joinGame() when you're ready to start/join the next game, or ConnectorMain.disconnect() to close all network connections like all nice clients should.


### Handling Winners/Losers
You can of course handle the winning/losing in the game yourself.  However, there are some built in methods to do this for you.

* If the winner of your game is the first person to complete a task first (e.g. win a race), your code can call ConnectorMain.sendIAmTheWinner() when the player has done this.  The server will then announce to all the other clients that this player has won.

* If the winner of your game is the last player left standing, your code can call ConnectorMain,sendOutOfGame() if your player is out of the game.  Once only one player is left, the server will end the game.

* Once a client's game is over, they should wait for all other clients to finish (indicated by checking if ConnectorMain.getGameStage() == GameStage.FINISHED", or call ConnectorMain.waitForGameToFinish().

* Once the game has finished, you can get the winner's name with ConnectorMain.GetWinnersName(). Also, the function ConnectorMain.areWeTheWinner() will return true if this player is the winner, and victory fireworks can be displayed on the client as appropriate.


### Other Notes
* There are also various helper methods in IGameClient which will inform your game of certain events, such as when a player joins/leaves, when the game has started/ended, and when data has been received from other clients.  You can do what you want when these occur.

* During a game, a list of the current players by id can be accessed with ConnectorMain.getCurrentPlayers().

* Since UDP is not guaranteed to arrive, nor arrive in the correct order, whenever a UDP packet is received it also includes the time it was sent (taken from the computer of the player who originally sent it).  If the order of the packets is important in your game, you can use this field to determine if a packet has been received out-of-order.

