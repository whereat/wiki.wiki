# Old Way: modified REST endpoint

* `POST /update` receives a Location, returns a list of Locations
* Horizontal scaling at application server layer, shared remote DB
* No caching, bottleneck at DB layer

![old-way](https://owncloud.whereat.io/index.php/apps/files_sharing/ajax/publicpreview.php?x=1920&y=607&a=true&file=old-way1.png&t=xKZ1WjJQceh7ubJ&scalingup=0)

# New Way: Pure relay server

* Maintain horizontal scaling at application server layer
* Clients open persistent websocket with application server
* Client sends one Location whenever they have a new one
* Client receives one Location at a time from other clients, whenever they arrive from the websocket
* Application server passes Locations through streams to Kafka
* Kafka serverpushes all Locations to all Application servers, which pass them to all open websockets
* Whole thing amounts to a large fan-out, with a mutable series of endpoints for each fan (like water flowing!)
* In order to do this: maintain a mutable set of WebSocketActorRefs in a DispatchActor, through which Kafka Consumer messages are routed and broadcast to WebSocketActors (and thus to websockets)

![new-way-1](https://owncloud.whereat.io/index.php/apps/files/?dir=%2Fmain%2Fshared%2Fdesign#/main/shared/design/new-way-1.png)
![new-way-2](https://owncloud.whereat.io/index.php/apps/files/?dir=%2Fmain%2Fshared%2Fdesign#/main/shared/design/new-way-2.png)
![new-way-3](https://owncloud.whereat.io/index.php/apps/files/?dir=%2Fmain%2Fshared%2Fdesign#/main/shared/design/new-way-3.png)
![new-way-4](https://owncloud.whereat.io/index.php/apps/files/?dir=%2Fmain%2Fshared%2Fdesign#/main/shared/design/new-way-4.png)

Some scratch code as proof of concept:

![scratch-code](https://owncloud.whereat.io/index.php/s/YNft6giY8441ctR)

