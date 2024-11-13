## About Ext_NWVars
NWVars are very usable in Garry's mod for when you want to share some variable with clients from server and don't bother adding networking it yourself. However, you need to know the type of variable you want to read or write and each of them are limited with shared 4096 amount limit as each creates new NetworkString. GNWVars instead use GNet which doesn't have normal net limits.

## Capability `ext_nwvar`

### Info
- ID: ![alt text][sh] `ext_nwvar`

### Functions

![alt text][sv] `Entity.SetGNWVar(self: Entity, key: any, var: any)` \
Sets entity's NetWork Variable

![alt text][sh] `Entity.GetGNWVar(self: Entity, key: any) -> var: any` \
Gets entity's NetWork Variable

![alt text][sh] `Entity.SetGNWVarCallback(self: Entity, key: any, callback: function)` \
Sets a function to be called when the NW var changes \
Callback arguments: `function(ent: Entity, key: any, old: any, new: any)`

[sv]: https://i.imgur.com/ms7VOvb.png "Server"
[sh]: https://i.imgur.com/OEu9WCI.png "Shared"
[cl]: https://i.imgur.com/Ob2t9EU.png "Client"