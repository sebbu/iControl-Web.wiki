> ## JSON Configuration in Detail
> It is highly recommended to use a JSON editor. If you do not want to use it for editing, you should use it for a syntax check. The app will silently fail on syntax errors or might even crash.

## General Structure
The following example shows the general structure of the JSON file:

1. `"pages"` is for the iPhone/iPad configuration. Screens are reachable by swiping horizontally. The last screen is an info screen.
* The info screen can be hidden by settings `"showInfoScreen"`: false. This should only be done after you have done all other configuration and when you are sure that everything is working.
* You can disable network response feedback in two ways: use the switch on the info screen to hide error alerts. Set `"coloredNetworkFeedback"`: false to not see flashing green/red button color. This is useful if your server does not respond correctly on network requests.
* If your device supports 3D Touch, you can configure "3D_Touch" with up to four commands.
* You can configure the pages in an array:
  * Each page has a `"pageLabel"` which is optional.
  * You can specify a request "timeout" (in seconds). The default value is 2.0 seconds.
  * You can modify the vertical spacing of the controls with "compactHeight" flag in order to fit more buttons on one screen.
  * Furthermore a page/screen has an array of "controls" (see details about it below).

### General Structure of the JSON file:
```json
{
  "showInfoScreen": true,
  "coloredNetworkFeedback": true,
  "3D_Touch": {
    "contextMenuLabel1": "All Off",
    "contextMenuIcon1": "Prohibit",
    "contextMenuCmd1": "http://1.1.1.1:2026/cmd1ContextAllOff"
  },
  "pages": [
    {
      "pageLabel": "General",
      "timeout": 2,
      "compactHeight": false,
      "controls": [
        {
          "_comment": "This is the first screen."
        }
      ]
    }
  ]
}
```

## iPhone/iPad Controls
For the iPhone/iPad there are 5 `"sizeType"` of button sizes to choose from:

* large: is one button in a row
* medium: are two buttons in a row
* small: are two pairs of buttons in a row (in sum: four)
* verySmall: are six buttons in a row (i.e. for dimmer)
* smallVertical: are two vertical pairs of buttons in a row (in sum: four)

For every `"sizeType"` of buttons you need to specify the exact number of headlines, button labels and commands. Just have a look how the app looks with the guiSample.json file and you will understand it. Use the blocks from guiSample.json as a template to create your controls.

You may specify an id if you need access from other apps (see section Interaction with other Apps).

Here is an example for the medium size button:
```json
{
  "sizeType": "medium",
  "headline1": "Light",
  "button1": "on",
  "cmd1": "http://http://1.1.1.1:2026/cmd1M",
  "cmd1Id": "uniqueCmdId1M",
  "button2": "off",
  "cmd2": "http://1.1.1.1:2026/cmd2M",
  "cmd2Id": "uniqueCmdId2M"
}
```