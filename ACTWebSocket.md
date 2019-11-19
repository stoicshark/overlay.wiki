The ACTWebSocket plugin provides several features over OverlayPlugin including
* More global hotkey controls
* Global control over size, opacity, and more
* Embedding on streaming programs
* Access the parser on multiple devices (ie. phone)
* More up to date Browser wrapper

Unfortunately it's a little more complicated to set up.

### Required Files
* [ACTWebSocket](https://mega.nz/#!wrQEnIZB!sXIsmJLLIougmy1VRfjUfVcekB71e7HDpd3RhCrduSc)

## Basic Installation
1. Unblock ACTWebSocket.zip and extract it anywhere. (in ACT folder recommended)

![](https://i.imgur.com/mHYCd3K.png)

2. In ACT under Plugins > Plugin Listing, Browse for and add ACTWebSocket.dll. Enable the Plugin.
3. Under Plugins > ACTWebSocket, make sure the following settings are set:
* Server Auto Start (with ACT Running) - checked
* Skin Dir On Act/OverlaySkin - checked
* Update Plugin Address - checked
* Host: Loopback (127.0.0.1)
* Port: 10501
* Use Miniparse Data - checked
* OverlayProc Auto Start (with Act) - checked

![](https://i.imgur.com/gpcFYCP.png)

4. Turn Server Status: On
5. Add URL: `http://stoicshark.github.io/overlay/`
6. Start/Stop OverlayProc, OverlayProc Manager should open in another window. If not, use Open Manager.
7. Select "Parser" from the overlay list and click New

![](https://i.imgur.com/Ocjn3e8.png)

ACTWebSocket should now be set up. You can close the OverlayProc Manager, it will run in the background. To reopen it, within the plugin use the the Open Manager button.

## Resizing Help
Resizing the parser can be a little difficult without visual aid.

In the OverlayProc Manager under the "Preperences" (sic) tab, setting the background to White will make it easier to find the bottom right corner of the overlay. Make sure to set it back to Transparent and toggle Show when done to refresh the overlay.
## Known issues
Closing the Settings window will not allow you to bring it up again on clicking the overlay's setting button. Either keep the Setting's window open once opened or restart the plugin or ACT completely to fix the issue.