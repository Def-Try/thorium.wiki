Thorium is built to work with multiple addons. It's loaded once on session startup and calls ![alt text][sh] `ThoriumReady` to let addons initialize their features that use Thorium.

### Installing
Thorium should be treated as an addon you simply add to your collection to minimize amount of lua files sent to client.
However, Thorium can be included in your own addon as well by building a non-conflicting "namespaced" version of it and including it instead.

-----------------

### How to use
You can use the ![alt text][sh] `ThoriumReady` (or ![alt text][sh] `ThoriumReady_NAMESPACE` in namespaced version) hook to know when Thorium has started.
```lua
hook.Add("ThoriumReady", "MyAddon.ThoriumStart", function()
    Log("Thorium started!")
    -- ...our code there...
end)
```

-----------------

### The `thorium.` shortcut
Most of functions and variables in Thorium starts with `thorium.` infront.
For example:
```lua
local buffer = thorium.gbuffer.New()
buffer:WriteUInt(32767)
buffer:WriteStringNT("hello, world")
thorium.file.Write("test.txt", buffer)
Log("lua/autorun/thorium_init.lua is located in addon \"%s\"", thorium.file.WhereIs("lua/autorun/thorium_init.lua"))
```

-----------------

[sv]: https://i.imgur.com/ms7VOvb.png "Server"
[sh]: https://i.imgur.com/OEu9WCI.png "Shared"
[cl]: https://i.imgur.com/Ob2t9EU.png "Client"