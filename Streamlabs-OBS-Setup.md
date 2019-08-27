This guide is for Streamlabs Open Broadcasting Software which you may find here: https://www.streamlabs.com/

## Basic Setup
_This guide assumes you've installed Streamlabs OBS and have knowledge of setting up Scenes and Sources. Have ACT and ACTWebSocket running during setup._
1. In Streamlabs OBS set up a new Browser Source and enter the following URL

`http://127.0.0.1:10501/github/stoicshark/overlay/?HOST_PORT=ws://127.0.0.1:10501/`

2. Delete anything inside the Custom CSS field and hit Ok
3. The parser should now be displayed inside Streamlabs OBS.
4. You may freely position the parser, to resize enter the Browser Source's properties and adjust the width and height manually

_A good starting point for width is 500 and 600 for height._
## Accessing the Settings Window
1. In Streamlabs OBS set up a new Brower Source and enter the following URL

`http://127.0.0.1:10501/github/stoicshark/overlay/settings.html`

2. Delete anything inside the Custom CSS field, set width to 700 and height to 500. Then hit Ok
3. Under Sources, right click on the Browser Source and select "Interact" to use the settings page
4. Save and remove or hide the Browser Source when done
## Interacting with the Overlay
_The parser overlay set up within Streamlabs OBS is separate from the overlay ACTWebSocket displays for you. To interact with Streamlabs OBS's overlay for viewers to see, do the following:_

1. 3. Under Sources, right click on the overlay's Browser Source and select "Interact" to interact with it.