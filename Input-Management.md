### The Input Manager

The new Input System in Unity is confusing, which is why people use the old Unity Input class.
However, Reign has a solution for the complicated setup that comes with the new Input System.

The Input Manager is a wrapper for the Unity Input System, it contains integrated functions to help with detecting input. 

The InputActionMap, named `Map`, is set from the `Bootstrapper` class which uses both the `inputAsset` and `actionMapName` to decide which input map - which contain discoverable input actions - to use.

***

### Detecting Input with the Input Manager class

**Button** inputs - where the key is detected just once - can be detected by using the `GetButton(name)` function where the parameter is the name of the input to find as written in the input action map. This then calls the `FindOrAddAction()` function which adds the action to a cached dictionary or searches from the dictionary if it is present. Then, internally, the `GetButton()` function will call `action.WasPerformedThisFrame()` from the discovered action of the name given.

**Values** can be detected by using the generic function `GetValue<T>(name)` where `T` is the type to return after the action is found from `FindOrAddAction()` and then `action.ReadValue<T>()` runs. If the value cannot be detected a `Debug.LogWarning()` will instead run and the default value of `T` will return.