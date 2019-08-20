This guide is for the vanilla Open Broadcasting Software which you may find here: https://www.obsproject.com

_Note that in order to set up the parser's settings in Streamlabs OBS, you must install and follow this guide too._

## Basic Setup
_This guide assumes you've installed OBS and have knowledge of setting up Scenes and Sources. Have ACT and ACTWebSocket running during setup._
1. In OBS set up a new Browser Source and enter the following URL

`http://127.0.0.1:10501/github/stoicshark/overlay/?HOST_PORT=ws://127.0.0.1:10501/`

2. Delete anything inside the Custom CSS field and hit Ok
3. The parser should now be displayed inside OBS.
4. You may freely position the parser, to resize enter the Browser Source's properties and adjust the width and height manually

_A good starting point for width is 500 and 600 for height._
## Accessing the Settings Window
1. In OBS set up a new Brower Source and enter the following URL

`http://127.0.0.1:10501/github/stoicshark/overlay/settings.html`

2. Delete anything inside the Custom CSS field, set width to 600 and height to 500. Then hit Ok
3. Either in the Preview Window or under Sources, right click on the the Browser Source and select "Interact" to use the settings page
4. Save and remove or hide the Browser Source when done