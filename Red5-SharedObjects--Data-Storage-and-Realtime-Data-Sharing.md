Other than being an excellent media server for streaming audio /video , Red5 is also a top-notch real-time data communication server. You can build exotic applications such for real-time messaging (chat), real-time data collection (IOT sensors), real-time data processing and publishing (real-time graphs) and much more.

The underlying tech used in data distribution / publishing applications is the SharedObject. SharedObjkects were introduced by Adobe Flash a good few years ago. Now even as Flash has faded into the past, SharedObjects are still growing strong. In the context of a real-time media server, a SharedObject is like a remote data bucket. As soon as you make any changes to this bucket, all subscribed points will automatically know about it. This is very useful in sending data broadcasts over a channel.

![Shared Object Read Write Ops](http://flashvisions.com/wp-content/uploads/2016/09/so-read-write.png)

<br>

### IN THE CONTEXT OF RED5, SHARED OBJECTS ARE CREATED / MANAGED IN TWO WAYS:
---

<br>

#### Client Side : 

Client side SharedObjects are created and manipulated on the client side on the server.These are also called RSO (Remote Shared Object). These are hence very closely tied to the type of client and it’s API capabilities. Actionscript 3 is a client side language which provides extensive APIs to work with sharedObjects. A RSO created from the client side is auto terminated once there are no more connections to it.

##### CLIENT INITIATED SHARED OBJECTS USAGE

    Chats
    Real-time user lists
    Multiplayer games
    Remote presentation software


#### Server Side : 

Server side SharedOnbjects are created  and manipulated on the server side (Red5). A Server side SharedObject is retained by the server and is not affected by the number of client connections to it. Optionally it is possible for a client to connect to a SharedObject initialized by the server. This is what we will mostly be dealing with throughout this lesson.

##### SERVER INITIATED SHARED OBJECTS USAGE

    Synchronizing clients
    Coordinating between clients
    Pushing data to clients
    Server-side data collection


<br>

### RED5 SHARED OBJECTS ARE TWO TYPES :
---

* **Persistent** : SharedObjects which are mapped to an actual file storage for data persistence. A Persistent SharedObject will retain data even after a server reboot.

 

* **Non-Persistent** : SharedObjects which are mapped in memory and hence do no persist. A non-persistent SharedObject is lost in the event of a server reboot.

Each relevant platform API (Server side or Client side) provides an optional Boolean parameter in its SharedObject creation function, to specify whether a persistent SharedObject is needed or a Non-Persistent one.

---

<br>

### CLIENT SIDE SHAREDOBJECT HANDLING
---

Red5 SharedObjects can be created from client side over RTMP / RTMPT / RTMPE connection using a compatible manipulation API. The most commonly used client side platform for SharedObject creation and manipulation is the Flash ecosystem, whose As3 language provides all the necessary APIs to work with SharedObjects.

The below code shows how we connect to the media server using a NetConnection. Once we are connected to the server, we initialize a Remote SharedObject over the existing connection and attach a change lister to it. The change handler is triggered whenever there a change made to the SharedObject’ data, either by a client or by the server.

<br>

#### CREATING A SHAREDOBJECT
---

```
var nc:NetConnection = new NetConnection();
nc.addEventListener(NetStatusEvent.NET_STATUS, onNetStatus);
nc.connect("rtmp://localhost/live");

 

function onNetStatus(event:NetStatusEvent):void
{
var nc:NetConnection = event.target as NetConnection;

if(event.info.code == "NetConnection.Connect.Success")
{
SharedObject so = SharedObject.getRemote("shObj",nc.uri);
so.addEventListener(SyncEvent.SYNC,syncHandler); //add event listener for Shared Object
so.connect(nc);
}
}
 

function syncHandler(event:SyncEvent):void
{

}
```

<br>

#### UPDATING A PROPERTY
---

You can update attributes on the SharedObject’s data from the client side, using the ‘setProperty’ method.

```
function changeValue(SharedObject so, String property, newValue:*)
{
so.setProperty(property,newValue);
}
```

<br>

#### HANDING CHANGE NOTIFICATIONS
---


The sync handler attached to the SharedObject on ‘SyncEvent’, is triggered whenever there is a change to the data of the SharedObject. You can read the data using SharedObject.data from the SharedObject. Optionally iterate over all properties as shown below. The Sync event object also carries a property called ‘changeList’, which has precise information about what properties were changed in the update. For more information browse through the official Adobe documentation page: http://help.adobe.com/en_US/FlashPlatform/reference/actionscript/3/flash/events/SyncEvent.html

```
function syncHandler(event:SyncEvent):void
{
SharedObject so = event.target as SharedObject;
for (var prop:* in so.data)
{
trace(prop + "=>"+ so.data[prop]);
}
}
```

<br>

#### EXAMPLE
---

The Red5 open source repository has a great example on client SharedObject handling. Checkout the flash example repository [https://github.com/Red5/red5-flash](https://github.com/Red5/red5-flash) and download the Shared Ball demo application: [https://github.com/Red5/red5-flash/blob/master/BallControl.fla](https://github.com/Red5/red5-flash/blob/master/BallControl.fla).

>>NOTE : You need Flash IDE to view the **fla** file.


<br>

### SERVER SIDE SHAREDOBJECT HANDLING
---

<br>
#### CREATING A SHAREDOBJECT
---

The code below demonstrates a method called getSharedObject, which is used to quickly get a new SharedObject and attach an `ISharedObjectListener` type object to it for observation using `addSharedObjectListener`.

You must take care not to attach `ISharedObjectListener` multiple times. Each SharedObject is created ta a given scope. For this example, we suppose the root scope or the application scope for SharedObject creation.

It is also important to note the ‘so.acquire()’ call. This ensures that your shared object is not automatically destroyed explicitly by the server due to idle-ness.


```
ISharedObject so = getSharedObject(this, this.getScope());

private ISharedObject getSharedObject(MultiThreadedApplicationAdapter app, IScope scope, String name)
{
// get the shared object
ISharedObject so = app.getSharedObject(scope, name);
if (so == null) {
if (!app.createSharedObject(scope, name, false)) {
log.warn("Chat SO creation failed");
return null;
}
// get the newly created shared object
so = app.getSharedObject(scope, name);
}
// ensure the so is acquired and our listener has been added
if (!so.isAcquired()) {
// acquire the so to prevent it being removed unexpectedly
so.acquire(); // In a "real" world implementation, this would need to be paired with a call to release when the so is no longer needed
// add a listener for detecting sync on the so
so.addSharedObjectListener(new SOListener());
}
return so;
}

 

private final class SOListener implements ISharedObjectListener
{
public void onSharedObjectClear(ISharedObjectBase so) {

}

public void onSharedObjectConnect(ISharedObjectBase so) {

}

public void onSharedObjectDelete(ISharedObjectBase so, String key) {

}

public void onSharedObjectDisconnect(ISharedObjectBase so) {

}

public void onSharedObjectSend(ISharedObjectBase so, String method, List<?> attributes) {

}

public void onSharedObjectUpdate(ISharedObjectBase so, IAttributeStore attributes) {

}

public void onSharedObjectUpdate(ISharedObjectBase so, Map<String, Object> attributes) {

}

public void onSharedObjectUpdate(ISharedObjectBase so, String key, Object value) {

}

}
```

<br>
#### UPDATING A PROPERTY
---


Once your SharedObject has been created, you can make changes to it by writing attributes to it. There are two ways to update a SharedObject on the server side. You can update a single attribute at a time or update multiple attributes at once. Use the latter method if you have multiple attributes to update and do not wish to trigger a change event every time.

Changes automatically propagate to clients and server side code via respective SharedObject sync handlers.


##### SINGLE ATTRIBUTE UPDATE

```
ISharedObject so = getSharedObject(this, this.getScope());

if (so != null)
{
// set the message attribute
so.setAttribute("message", "hello");
}
else
{
// Failed
}
```
 

 

##### MULTIPLE ATTRIBUTES UPDATE

```
ISharedObject so = getSharedObject(this, this.getScope());

if (so != null)
{
// set the message attribute
so.beginUpdate();
so.setAttribute("name", name);
so.setAttribute("age", age);
so.endUpdate();
}
else
{
// failed
}
```
 

If in case you wish to force a false change event on the SharedObject without making an actual change, you can use the setDirty(boolean) method. This will automatically cause update notification, assuming that something has changed on the SharedObject.

 

##### FORCE UPDATE
 
```
ISharedObject so = getSharedObject(this, this.getScope());

if (so != null)
{
so.setDirty(true);
}
else
{
// failed
}
```

<br>
#### HANDING CHANGE NOTIFICATIONS
---

The ISharedObjectListener object which is attached to a SharedObject via ‘addSharedObjectListener’, provides information and hooks to operations performed on the SharedObject.

```
so.addSharedObjectListener(new SOListener());
```

* **onSharedObjectClear** : Trigged when SharedObject is cleared up using the ‘so.clear()’ method.
 

* **onSharedObjectConnect** :Trigged when a client connects to a shared object.
 

* **onSharedObjectDelete** :Called when an attribute is deleted from the shared object.
 

* **onSharedObjectDisconnect** : Called when a client disconnects from a shared object.

 
* **onSharedObjectSend** : Called when a shared object method call is sent.
 

* **onSharedObjectUpdate(ISharedObjectBase so, IAttributeStore attributes)** : Called when multiple attributes of a shared object are updated.
 

* **onSharedObjectUpdate(ISharedObjectBase so, Map<String, Object> attributes)** : Called when multiple attributes of a shared object are updated.

 
* **onSharedObjectUpdate(ISharedObjectBase so, String key, Object value)** : Called when a shared object attribute is updated.


<br>

```
private final class SOListener implements ISharedObjectListener
{
public void onSharedObjectClear(ISharedObjectBase so) {

}

public void onSharedObjectConnect(ISharedObjectBase so) {

}

public void onSharedObjectDelete(ISharedObjectBase so, String key) {

}

public void onSharedObjectDisconnect(ISharedObjectBase so) {

}

public void onSharedObjectSend(ISharedObjectBase so, String method, List<?> attributes) {

}

public void onSharedObjectUpdate(ISharedObjectBase so, IAttributeStore attributes) {

}

public void onSharedObjectUpdate(ISharedObjectBase so, Map<String, Object> attributes) {

}

public void onSharedObjectUpdate(ISharedObjectBase so, String key, Object value) {

}

}
```

#### GET STATISTICS

You can get information on your SharedObject usage, through the `ISharedObjectStatistics` Object.

```
ISharedObject so = getSharedObject(this, this.getScope());

if (so != null)
{
ISharedObjectStatistics stats = so.getStatistics();
}
else
{
// failed
}

```


For more info, check out docs about ISharedObjectStatistics : [http://red5.org/javadoc/red5-server-common/org/red5/server/api/statistics/ISharedObjectStatistics.html](http://red5.org/javadoc/red5-server-common/org/red5/server/api/statistics/ISharedObjectStatistics.html)