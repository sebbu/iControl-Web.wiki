> ## JSON Configuration in Detail
> It is highly recommended to use a JSON editor. If you do not want to use it for editing, you should use it for a syntax check. The app will silently fail on syntax errors or might even crash.

## General Structure
`"pagesWatch"` is for the Apple watch. Screens are reachable via table drill down (as it is commonly used in other apps, i.e. in Apple settings app).

* The screen has a `"pageLabel"` which is displayed in the first line.
* On the watch you can only specify one request "timeout" for all controls.
* You can configure if you want haptic (and sound) feedback whenever you press a button with the flag "`hapticNetworkResponseFeedback"`.
* If you want to use the glance for iControl Web, you may specify a request which can be more seen as a sensor with `"glanceTextUrl"`.
* If the (glance) sensor request fails, the `"glanceErrorText"` is displayed. If you want to use the glance, but you do not have an appropriate sensor, simply write something wrong to `"glanceTextUrl"`, i.e. `"glanceTextUrl"`: `"http://1.1.1.1:2026/glanceTextUrl"`. No network request is send out and the `"glanceErrorText"` is displayed directly. The glance can still be used as a shortcut to open the app.
* Although the `"pagesWatch"` object is an array, there is only one screen on the watch (and the array must consist of one object), but a page can have subpages (see below).

General Structure of the JSON file:
```json
{
  "showInfoScreen": true,
  "coloredNetworkFeedback": true,
  "3D_Touch": {
    "contextMenuLabel1": "All Off",
    "contextMenuIcon1": "Prohibit",
    "contextMenuCmd1": "http://1.1.1.1:2026/cmd1ContextAllOff"
  },
  "pagesWatch": [
    {
      "pageLabel": "iControl",
      "timeout": 2,
      "hapticNetworkResponseFeedback": true,
      "glanceTextUrl": "http://www.irtp.de/test.txt",
      "glanceErrorText": "Status not available",
      "controls": [
        {
          "contextMenuLabel1": "All Off",
          "contextMenuIcon1": "Decline",
          "contextMenuCmd1": "http://1.1.1.1:2026/cmd1MContextAllOff"
        },
        {
          "_comment": "This is the first screen on watch."
        },
        {
          "subPageLabel": "Garage",
          "controls": [
            {
              "_comment": "This is a sub screen (table drilldown)."
            }
          ]
        }
      ]
    }
  ]
}
```

## Apple Watch Controls
For the Apple watch there are 2 `"sizeType"` of button sizes, a "label" and a sub page to choose from. The buttons must be of `"sizeType"`:

* large: is one button in a row
* medium: are two buttons in a row

For every `"sizeType"` of buttons you need to specify the exact number of button labels and commands. As screen size is limited there is no headline by default, but you can specify a `"label"` for instead. Large buttons, labels and sub pages can have a colored dot in front: `"color"` **(yellow, orange, purple, green, cyan, blue, clear, none)** where `"none"` is like no color and `"clear"` is also no color but the button is indented.

Here is an example for the medium size button (it does not take a color):
```json
{
  "sizeType": "medium",
  "button1": "on",
  "cmd1": "http://1.1.1.1:2026/cmd1Mon",
  "button2": "off ️",
  "cmd2": "http://1.1.1.1:2026/cmd2Moff"
}
```

For a **sub page** you have to specify a `"subPageLabel"` and you can specify a `"color"`. The label and color are also used on the sub page as headline which is underlined with the color. It also has a `"controls"` array for buttons, labels and sub pages.

Here is an example for a sub page:
```json
{
  "subPageLabel": "Other",
  "color": "green",
  "controls": [
    {
      "sizeType": "large",
      "button1": "on",
      "cmd1": "http://1.1.1.1:2026/cmd1Mon",
      "color": "orange"
    }
  ]
}
```

On every page and subpage, it is possible to define up to four context menu items individually. It is reached with a force touch. Possible use cases are

* controls which have an impact (i.e. a garage door should not be opened/closed by accident)
* scene controls which have a meaning for all controls (i.e. turn all lights off for this room)

A context menu entry must have a label, a command and an icon. The names of the icons are predefined by Apple as [WKMenuItemIcon](https://developer.apple.com/documentation/watchkit/wkmenuitemicon). Simply use the short strings (i.e. Accept, Play, Pause, More, ...).

You must specify at most one context menu part for a each page. Here is an example with 2 buttons:
```json
{
  "contextMenuLabel1": "All Off",
  "contextMenuIcon1": "Decline",
  "contextMenuCmd1": "http://1.1.1.1:2026/cmd1MContextAllOff",
  "contextMenuLabel2": "All On",
  "contextMenuIcon2": "Accept",
  "contextMenuCmd2": "http://1.1.1.1:2026/cmd2MContextAllOn"
}
```