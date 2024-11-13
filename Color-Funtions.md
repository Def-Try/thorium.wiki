## About Ext_Color
This extension adds a bunch of color functions.

## Capability `ext_color`

### Info
- ID: ![alt text][sh] `ext_color`
- Accessed with: `thorium.color`

### Functions

![alt text][sh] `color.FromHex(hexstring: string) -> Color` \
Create color from a hex string

![alt text][sh] `Color.ToLuminance(self: Color) -> number` \
Converts color to a luminance - how "bright" color is.

![alt text][sh] `Color.ToHex(self: Color) -> string` \
Converts color into a hex string

![alt text][sh] `Color.ToGrayscale(self: Color) -> Color` \
Converts color into a hex string

![alt text][sh] `Color.Invert(self: Colorm invert_alpha: boolean) -> Color` \
Converts color into a hex string

![alt text][sh] `Color.SetBrightness(self: Color, bright: number) -> Color` \
Sets color brightess

### Other fields

![alt text][sh] `color.SERVER: Color` = `Color(156, 241, 255, 200)` \
![alt text][sh] `color.CLIENT: Color` = `Color(255, 241, 122, 200)` \
![alt text][sh] `color.MENU: Color` = `Color(100, 220, 100, 200)` \
![alt text][sh] `color.SERVER_ERR` = `Color(136, 221, 255, 200)` \
![alt text][sh] `color.CLIENT_ERR` = `Color(255, 221, 102, 200)` \
![alt text][sh] `color.MENU_ERR` = `Color(120, 220, 100, 200)` \
![alt text][sh] `color.REALM` = `Varies, based on current realm`

[sv]: https://i.imgur.com/ms7VOvb.png "Server"
[sh]: https://i.imgur.com/OEu9WCI.png "Shared"
[cl]: https://i.imgur.com/Ob2t9EU.png "Client"