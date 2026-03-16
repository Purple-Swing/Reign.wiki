### App

The App script uses the **AppData** scriptable object to determine settings for the game, similar to a json.

The App script contains the **IDataHandler** interface so that when save data is loaded, the screen resolution is set based upon the **DATA.ScreenResolution_Resolution** that is passed in as a parameter.

It also harbours the Action_HangApplication which invokes when **HangApplication()** is called.

<hr>

### App Data
App Data contains the App name and version. As well as the Discord app ID for the Discord RPC, if the Discord RPC should be enabled, if it is a debug build and also if screenshotting is enabled.