### The Config Class

After installing Reign and opening it in Unity, you may notice the Configuration folder. We will focus on the Config class inside of this folder.

The Config class is a static partial class that is split between `Config.Reign` and `Config.Project`. 

***

`Config.Reign` is an important class that contains the version number for the current Reign installation, it can be accessed through the variable `Config.Reign.VERSION`. It also contains a readonly dictionary of contributors with their name and social link under the variable name `Config.Reign.CONTRIBUTORS`.

***

`Config.Project` is a more important class that contains information about your project, it is excluded by the Reign Updater, meaning that any changes will not be overridden. 

Here is a list of all default fields:

* `VERSION` - The current version of your project, separate from the Project Settings in Unity
* `NAME` - The name of the project, separate from the Project Settings in Unity
* `COMPANY` - The creators of the project or who the project is licensed to, separate from the Project Settings in Unity
* `ENCRYPTED_SAVES` - Controls if the Save Manager should encrypt save files
* `SAVE_FILE_NAME` - The name, including the file extension, that the file should be saved as in the persistent data path
* `SAVE_FILE_PASSWORD` - The password that the save file should be encrypted with
* `SAVE_FILE_SALT` - The salt that the save file should be encrypted with
* `SAVE_ENCRYPTION_ITERATIONS` - The number of iterations that the save file should be encrypted and decrypted with
* `DISCORD_ENABLED` - Controls if the Discord Rich Presence system should attempt to work
* `DEBUG_SPIT_SAVE_VALUES` - An optional debug flag to log the Mixer Group Values, Fullscreen mode and Screen Resolution from the save file.

Extra fields can be added inside of this class, for example: `DEBUG_DISCORD_STATUS` which could show the active status of the Discord Manager, or `DEBUG_SHOW_PATHFINDING` which could be used for your own game to show NavMesh Agent paths.