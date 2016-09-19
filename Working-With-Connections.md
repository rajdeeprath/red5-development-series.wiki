Red5 is a very versatile media server.The open source version supports RTMP, Websockets, whereas the professional version augments with RTSP, HLS, and WebRTC connections. Since this is our open source targeted topic. Within Red5 server, all standard connections (other than HLS, WebRTC, and WebSockets) conform to the `IConnection` interface. WebSocket connections, on the other hand, are of type `WebSocketConnection`. 

We shall initially go about handling the `IConnection` type connections and then take a brief look at `WebSocketConnection` for WebSockets.

 

### IConnection :

In Red5 generally, all connections coming from a RTMP client such as flash / java are of type `IConnection`. In Red5pro this would extend to RTSP connections as well. The connection handlers in Application main class (as we saw earlier) pass in the `IConnection` object associated with that connection.

I can then use this object to run different operations on the connection. you can find details of all methods / properties offered by the `IConnection` interface here: [http://red5.org/javadoc/red5-server-common/org/red5/server/api/IConnection.html](http://red5.org/javadoc/red5-server-common/org/red5/server/api/IConnection.html)

Looking at its sub-classes you will notice that a `IConnection` is implemented by `RTMPConnection` and `RTMPMinaConnection`, and is inherited by interfaces like `IServiceCapableConnection` and `IStreamCapableConnection`. Going further you will notice that its parent interfaces suggest that it is capable of storing attributes as well. In a gist this highlights the overall capability of the `IConnection` object.


Let us see as few short snippet based examples on how we can interact with the `IConnection` object.


***

##### ACCESSING THE CURRENT CONNECTION

While each handler does provide the `IConnection` object associated with the connection that causes it to be triggered (such as appConnect or appDisconnect handlers), sometimes you just need to access the current client connection. "CurrentConnection" in this context means, **the connection which causes the code to be triggered.**

To access the `IConnection` associated with the current(accessing) connection inside any method use the following code :

```
IConnection conn = Red5.getConnectionLocal(); 
```



##### ACCESSING THE CURRENT CONNECTION

While each handler does provide the `IConnection` object associated with the connection that causes it to be triggered (such as appConnect or appDisconnect handlers), sometimes you just need to access the current client connection. "CurrentConnection" in this context means, **the connection which causes the code to be triggered.**

To access the `IConnection` associated with the current(accessing) connection inside any method use the following code :

```
IConnection conn = Red5.getConnectionLocal(); 
```




