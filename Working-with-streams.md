Streams are the core of all audio / video operations in the context of a media server. Red5 stream objects encapsulate information about client / server streams for both recording and playback of live / recorded content. Hence is important to understand the basic of how to work with a Red5 stream object to be able to control the various aspects of a stream.

&nbsp;

The first thing to understand is that each stream in Red5 API is an IStream object. The IStream object further diversifies into other sub-types based on the purpose and origination fo the stream. Example: <a title="interface in org.red5.server.api.stream" href="http://red5.org/javadoc/red5-server-common/org/red5/server/api/stream/IBroadcastStream.html">IBroadcastStream</a>, <a title="interface in org.red5.server.api.stream" href="http://red5.org/javadoc/red5-server-common/org/red5/server/api/stream/IClientBroadcastStream.html">IClientBroadcastStream</a>, <a title="interface in org.red5.server.api.stream" href="http://red5.org/javadoc/red5-server-common/org/red5/server/api/stream/IClientStream.html">IClientStream</a>, <a title="interface in org.red5.server.api.stream" href="http://red5.org/javadoc/red5-server-common/org/red5/server/api/stream/IPlaylistSubscriberStream.html">IPlaylistSubscriberStream</a>, <a title="interface in org.red5.server.api.stream" href="http://red5.org/javadoc/red5-server-common/org/red5/server/api/stream/ISingleItemSubscriberStream.html">ISingleItemSubscriberStream</a>, <a title="interface in org.red5.server.api.stream" href="http://red5.org/javadoc/red5-server-common/org/red5/server/api/stream/ISubscriberStream.html">ISubscriberStream</a>

&nbsp;
<ul>
 	<li><a title="interface in org.red5.server.api.stream" href="http://red5.org/javadoc/red5-server-common/org/red5/server/api/stream/IBroadcastStream.html">IBroadcastStream</a> : Provides access to a and information about a stream which is being broadcasted.</li>
 	<li><a title="interface in org.red5.server.api.stream" href="http://red5.org/javadoc/red5-server-common/org/red5/server/api/stream/ISubscriberStream.html">ISubscriberStream</a> : Provides access to a and information about a subscriber stream which is being subscribed to.</li>
</ul>
&nbsp;

You can explore the APIs in details by inspecting each interface and its implementation individually, starting at <a href="http://red5.org/javadoc/red5-server-common/org/red5/server/api/stream/IStream.html">IStream </a>

In a Red5 application main class (MultiThreadedApplicationAdapter), you will find several handlers which are specific to stream operations. You can use these handlers to gain access to the stream object in the context.

&nbsp;

<strong>NOTE</strong>: you can use eclipse -&gt; <strong>Right Click -&gt; Source -&gt; Override/Implement</strong>, to see available handlers fo ryour MultiThreadedApplicationAdapter,

&nbsp;

```

@Override
public void streamBroadcastClose(IBroadcastStream arg0) {
// TODO Auto-generated method stub
super.streamBroadcastClose(arg0);
}

@Override
public void streamBroadcastStart(IBroadcastStream stream) {
// TODO Auto-generated method stub
super.streamBroadcastStart(stream);
}

@Override
public void streamPublishStart(IBroadcastStream stream) {
// TODO Auto-generated method stub
super.streamPublishStart(stream);
}

@Override
public void streamRecordStart(IBroadcastStream stream) {
// TODO Auto-generated method stub
super.streamRecordStart(stream);
}

@Override
public void streamRecordStop(IBroadcastStream stream) {
// TODO Auto-generated method stub
super.streamRecordStop(stream);
}

@Override
public void streamSubscriberClose(ISubscriberStream stream) {
// TODO Auto-generated method stub
super.streamSubscriberClose(stream);
}

@Override
public void streamSubscriberStart(ISubscriberStream stream) {
// TODO Auto-generated method stub
super.streamSubscriberStart(stream);
}

```
&nbsp;

<hr />

&nbsp;

<strong>streamBroadcastStart</strong> : Called when a broadcast stream starts

<strong>streamBroadcastClose</strong> : Called when a broadcast stream closes

<strong>streamPublishStart</strong> : Called when a broadcast stream starts publishing.

<strong>streamRecordStart</strong> : Called when a broadcast stream starts recording.

<strong>streamRecordStop</strong> : Called when a broadcast stream stops recording.

<strong>streamSubscriberStart</strong>: Called when a subscriber stream starts.

<strong>streamSubscriberClose</strong> : Called when a subscriber stream stops.

&nbsp;

You can explore more handlers by looking up the MultiThreadedApplicationAdapter or ApplicationAdapter class on official java docs.

> If you look at the class hierarchy, ClientBroadcastStream is the actual class representing a broadcast stream from a publisher, whereas the IBroadcastStream interface is a generic way to represent a broadcast stream. Hence we can cast an IBroadcastStream to a ClientBroadcastStream. For more info take a look at the Javadoc for IBroadcastStream: http://red5.org/javadoc/red5-server-common/org/red5/server/api/stream/IBroadcastStream.html

&nbsp;

<hr />

&nbsp;
<h4>RECORDING A LIVE STREAM</h4>
&nbsp;

To record a live stream we use the saveas method of the IBroadcastStream class. http://red5.org/javadoc/red5-server-common/org/red5/server/api/stream/IBroadcastStream.html#saveAs-java.lang.String-boolean-

The following snippet shows how to record a live stream as soon as it starts.

```
@Override
public void streamPublishStart(IBroadcastStream stream) {

try 
{
   ClientBroadcastStream bStream = (ClientBroadcastStream) stream;
   if(!bStream.isRecording()) {
      bStream .saveAs(bStream .getPublishedName(), false);
   }   
} 
catch (IOException | ResourceNotFoundException | ResourceExistException e) {
    e.printStackTrace();
}

super.streamPublishStart(stream);
}

```

&nbsp;

The second parameter of the saveas method defines whether recordings are overwritten or appended. Recorded streams are stored in your application's stream directory by default.


&nbsp;
<h4>STOP A RECORDING</h4>
&nbsp;

Similarly to stop an ongoing record of a live stream we use the stopRecording method of the ClientBroadcastStream class. http://red5.org/javadoc/red5-server-common/org/red5/server/stream/ClientBroadcastStream.html#stopRecording--


The following snippet shows how to stop recording a live stream.

```

public void stopRecording(IBroadcastStream stream) {

try 
{
   ClientBroadcastStream bStream = (ClientBroadcastStream) stream;
   if(bStream.isRecording()) {
      bStream.stopRecording();
   }
} 
catch (IOException | ResourceNotFoundException | ResourceExistException e) {
    e.printStackTrace();
}

super.streamPublishStart(stream);
}

```



&nbsp;
<h4>CLOSING A STREAM FROM SERVER</h4>
&nbsp;

A stream object can be closed from the server side code at any time using the close method of the IStream interface. http://red5.org/javadoc/red5-server-common/org/red5/server/api/stream/IStream.html#close--

The snippet below shows how we can close a broadcast stream as it starts, thereby rejecting a publish action.

&nbsp;

```
@Override
public void streamBroadcastStart(IBroadcastStream stream) {
 stream.close();
 super.streamBroadcastStart(stream);
}

```
&nbsp;

&nbsp;
<h4>FETCHING STREAM STATISTICS</h4>
&nbsp;

Sometimes it may be important for your project to collect live statistics about a broadcast session. The snippet below demonstrates how to gather statistics about a broadcast stream. You need to first cast the IBroadcastStream into a IClientBroadcastStream. Then you can access the stats using the 'getStatistics' method.

&nbsp;

```
@Override
public void streamBroadcastStart(IBroadcastStream stream) {

IClientBroadcastStream broadcastStream = (IClientBroadcastStream) stream;
IClientBroadcastStreamStatistics stats = broadcastStream.getStatistics();

super.streamBroadcastStart(stream);
}

```
&nbsp;

You can explore the 'IClientBroadcastStreamStatistics' class for more details http://red5.org/javadoc/red5-server-common/org/red5/server/api/statistics/IClientBroadcastStreamStatistics.html

&nbsp;
<h4></h4>

<hr />

&nbsp;
<h3>SERVER SIDE STREAMS</h3>
&nbsp;

Server side streams are Stream objects generated on the server and streamed to the client. A practical example of this is a tv station / radio station use case.

Let us see how we can create a simple server side stream. The snippet below shows how to create a server stream object, add a media to it and start it in loop mode. Each server stream must be created at a scope. The example below creates a server stream at the application scope.

&nbsp;

&nbsp;

```
@Override
public boolean appStart(IScope arg0)
{
IServerStream serverStream = StreamUtils.createServerStream(scope, "test");
SimplePlayItem item=SimplePlayItem.build("DarkKnight.flv");
serverStream.addItem(item);
serverStream.setRepeat(true);
serverStream.start();

return super.appStart(arg0);
}

```
&nbsp;

The media to be added, must exist in your 'streams' directory. ie: the default streams location for your red application.

You can add more than one item to create a playlist. To explore options lookup the official Javadoc page: http://red5.org/javadoc/red5-server/org/red5/server/api/stream/IServerStream.html