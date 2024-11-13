## About GNet
GNet is a better abstraction over default gmod `net` library. It's pure lua and does not use any remove server - everything is done with default `net`. It offers support for automatic data compression and chunking - theoretically allowing for transfer of infinite amount of data.

## Capability `net`

### Info
- ID: ![alt text][sh] `net`
- Accessed with: `thorium.gnet`

### Functions

![alt text][sh] `GNet.Start(message: string) -> NetHandle` \
Creates new NetHandle

![alt text][sh] `GNet.Receive(message: string, callback: function)` \
Adds a net message handler. Only one receiver can be used to receive the message <br>
If message was received from another ![alt text][cl] client, "p2p_" should be appended to the beginning <br>
Callback arguments: `function(handle: NetHandle, size: integer, from: Player|Entity|nil)`

![alt text][sh] `GNet.Send(handle: ByteBuffer|NetHandle, target: string|Entity|Player, docompress: boolean?, dochunk: boolean?)` \
Sends a NetHandle over network  <br>
If on ![alt text][cl] client, and target is not set, set to `Entity(0)` or "SERVER" will send to server.  <br>
If on ![alt text][sv] server, and target is set to "BROADCAST", will broadcast to everyone  <br>

--------

## Class `NetHandle`

--------
### Info
- Inherits: `ByteBuffer`

--------
### Reading functions

![alt text][sh] `NetHandle.ReadEntity(self: NetHandle, ent: any) -> ent: Entity` \
Reads entity from buffer. Reads 2 bytes.

--------
### Writing functions

![alt text][sh] `NetHandle.WriteEntity(self: NetHandle, ent: Entity) -> self: ByteBuffer` \
Writes entity to buffer. Writes 2 bytes.


[sv]: https://i.imgur.com/ms7VOvb.png "Server"
[sh]: https://i.imgur.com/OEu9WCI.png "Shared"
[cl]: https://i.imgur.com/Ob2t9EU.png "Client"