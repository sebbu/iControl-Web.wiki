"pages" - Screens are reachable by swiping horizontally. The last screen is an info screen.

- **Info screen**
  - Can be hidden by setting `"showInfoScreen": false`.  
    *This should only be done after you have done all other configuration and when you are sure that everything is working.*
  - You can disable network response feedback in two ways:
    1. Use the switch on the info screen to hide error alerts.
    2. Set `"coloredNetworkFeedback": false` to not see flashing green/red button color.  
       *Useful if your server does not respond correctly on network requests.*
  - If your device supports 3D Touch, you can configure `"3D_Touch"` with up to four commands.

- **Pages configuration**
  - You can configure the pages in an array:
    - Each page has a `"pageLabel"` which is optional.
    - You can specify a request `"timeout"` (in seconds). Default: `2.0` seconds.
    - You can modify the vertical spacing of the controls with `"compactHeight"` flag to fit more buttons on one screen.
    - Each page/screen has an array of `"controls"` (see details below).