## About Ext_Print
1. By default Garry's Mod doesn't have a nice way to print stuff from addons and little to no one bothers to add proper logging with identifying the addon. Thorium solves that problem by creating new print functions.
2. This extension in general adds functions that print out data nicer.

## Capability `ext_print`

### Info
- ID: ![alt text][sh] `ext_print`

### Functions

![alt text][sh] `printf(text: string, ...: any)` \
Similar to print, with the exception of that it automatically formats first string with arguments

![alt text][sh] `Log(text: string, ...: any)` \
Same as printf, but appends addon name at the start

![alt text][sh] `Debug(text: string, ...: any)` \
Same as printf, but appends a bunch of info about caller at the start

![alt text][sh] `PrintTable(tbl: table, indent: integer, done: table)` \
Prints table

[sv]: https://i.imgur.com/ms7VOvb.png "Server"
[sh]: https://i.imgur.com/OEu9WCI.png "Shared"
[cl]: https://i.imgur.com/Ob2t9EU.png "Client"