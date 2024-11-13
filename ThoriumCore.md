## About ThoriumCore
ThoriumCore is a "codename" for container for Thorium core functions and fields. These functions include stuff to initialise other thorium modules.

### Functions

![alt text][sh] `thorium.HasCapability(capability: string) -> boolean` \
Checks if Thorium has capability loaded

![alt text][sh] `thorium.GetCapabilityVersion(capability: string) -> version: string` \
Gets capability version

![alt text][sh] `thorium.LoadCapability(file: string, capability: string|nil, client: boolean|nil, cap_ver: string|nil) -> success: boolean, module_or_error: any` \
Loads thorium capability

### Fields

![alt text][sh] `thorium.VERSION: string` Thorium Version

[sv]: https://i.imgur.com/ms7VOvb.png "Server"
[sh]: https://i.imgur.com/OEu9WCI.png "Shared"
[cl]: https://i.imgur.com/Ob2t9EU.png "Client"