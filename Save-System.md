### Data Structures
**GameData** (by default) contains **ScreenResolution**, **PostProcessData**, a list of **KeyBindings** and a constructor to initialise said values.

Every script that needs to save or load data must use the **IDataHandler** interface for modular data management, every script that has this interface is executed for each action (save and load).

<hr>

### Encryption

When data is saved, it is encrypted and sent to the **Application.persistentDataPath**. <br>
However when data is loaded, the encrypted cipher is decrypted from bytes to a large string.

<hr>

Data loads when the **OriginSystem** invokes **Action_OnAwake**, and saves when the **OriginSystem** invokes **Action_OnGameQuit**.