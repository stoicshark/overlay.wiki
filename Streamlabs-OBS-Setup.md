This guide is for Streamlabs Open Broadcasting Software which you may find here: https://www.streamlabs.com/

_Note that in order to set up the parser's settings in Streamlabs OBS, you must install and follow the [OBS Setup](https://github.com/stoicshark/overlay/wiki/OBS-Setup) guide too._
## Basic Setup
_This guide assumes you've installed Streamlabs OBS and have knowledge of setting up Scenes and Sources. Have ACT and ACTWebSocket running during setup._
1. In Streamlabs OBS set up a new Browser Source and enter the following URL

`http://127.0.0.1:10501/github/stoicshark/overlay/?HOST_PORT=ws://127.0.0.1:10501/`

2. Delete anything inside the Custom CSS field and hit Ok
3. The parser should now be displayed inside Streamlabs OBS.
4. You may freely position the parser, to resize enter the Browser Source's properties and adjust the width and height manually

_A good starting point for width is 500 and 600 for height._
## Accessing the Settings Window
_For whatever reason Streamlabs OBS doesn't have the Interact feature for Browser Sources, it's been in the planning phase for over a year now. Luckily there's a work-around for this but it's not elegant._

1. You must have already set the settings for the parser in vanilla OBS. That guide is [here](https://github.com/stoicshark/overlay/wiki/OBS-Setup)
2. Make sure both OBS and Streamlabs OBS are not running
3. Access the AppData/Roaming folder
* Found at `C:\Users\USERNAME\AppData\Roaming`
* Alternatively from the Start Menu you can Run the command `%appdata%`
4. Find the `obs-studio` folder and inside find the `plugin_config` folder
5. Copy the `obs-browser` folder
6. Return to the AppData/Roaming folder
7. Find the `slobs-client` folder and inside find the `plugin_config` folder
8. Paste the `obs-browser` folder copied from earlier
9. Your settings from OBS should now be copied over to Streamlabs OBS