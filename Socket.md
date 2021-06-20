<h2> Retrieving data </h2>

### Sockets

- Connect via a Socket to `[Your Quests ip]:53501`.
- 4 bytes will be sent which give you the length of the response (as int). 
- Then you can read the rest of the data. 
 
**Note:** The Socket can currently only serve one client and send the current status every 50ms, it's not guaranteed that the connection stays open, so it's best you make your application reconnect automatically and check if the socket is already in use.