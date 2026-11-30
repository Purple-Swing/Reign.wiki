### The Scene Manager

Much like Unity has its own `SceneManager` script which is in charge of loading scenes, Reign has a wrapper for it - named the same - that utilises the `SceneTransitioner`.

Reign's Scene Manager has an important asynchronous function named `LoadSceneAsync(sceneName, overlayFadeDuration, progress)`. The parameters are underlined as follows:
* `sceneName` - The name of the scene in the build menu to move to
* `overlayFadeDuration` - The duration of the fade overlay that hides the load between two scenes
* `progress` - An action that returns the progress of the scene loading, revealed to be used in UI

***

On the surface, `LoadSceneAsync()` works exactly as it does in Unity's Scene Manager, it is an async Task so it can be called with a discard (`_ = LoadSceneAsync()` or awaited `await LoadSceneAsync()`).