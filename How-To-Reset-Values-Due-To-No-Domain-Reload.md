## Static Events

We define static events just as a wrapper around non-static events so, when a game object gets destroyed (or the scene is unloaded), the subscriptions on the event gets reset automatically.

```
class LevelMaster
{
    public static event Action GameStarted
    {
        add => Instance.GameStarted_ += value;
        remove => Instance.GameStarted_ -= value;
    }
}
```

The events which are on non-gameobjects can still be defined as static and resetting them is done via Atesh's Application Play/Edit mode events system which is described below.

## Play/Edit Mode Events in Atesh.Unity.Application

* EnteredEditMode: Most variables (properties, fields, events, etc.) must be reset in this event because their values are assigned during play mode and they must return to the initial state (null or zero) after exiting play mode.
<br><br>
```
class GameMaster
{
    static void Application_EnteredEditMode()
    {
        ConfirmingQuit = false;
        CurrentTool = null;
        Resolutions_.Clear();
        RenderPipelines.Clear();
        ToolStack.Clear();

        Quitting = null;
        QuitConfirmationRequested = null;
        CurrentToolChanged = null;
    }
}
```

* ExitingEditMode: Variables used in editor code must be reset in this event because they need to be in initial state when entering the play mode.
<br><br>
SavedGames class has a regular field which gets reset in regular EnteredEditMode event but its Load/Save related events are used in editor via TheSettlementsWindow so those events get reset in ExitingEditMode right before entering play mode.
```
class SavedGames
{
    static void Application_ExitingEditMode()
    {
        GameLoaded = null;
        GameSaving = null;
    }
}
```

* EnteredPlayMode and ExitingPlayMode: There is no need/reason to use these events in a built game app at the time of writing this documentation because these events may run too late (after entering play mode) or too early (before exiting play mode) to handle something. We may need to use them rarely for few editor related exceptions as mentioned below.
<br><br>
Exception: GameMaster must unsubscribe from Unity's Application.wantsToQuit event before actually exiting play mode otherwise Unity shows this "Application.wantsToQuit: returned false but this is ignored in the Editor.". We use ExitingPlayMode only for this reason.

`static void Application_ExitingPlayMode() => Application.wantsToQuit -= Application_WantsToQuit;`

## OnValidate

Auto-calculated backing fields of some scriptable objects must be reset in OnValidate message of the script they are part of. This method of resetting is easier than subscribing to Play/Edit Mode Events. Scriptable objects in the editor live and keep values forever. Their calculated backing fields needs reset only when a value in the inspector is modified so the next time that value is requested, the backing field can be recalculated regardless when it was requested in play mode or edit mode.

```
class BuildingType
{
    public ReadOnlyResourceAmountsDictionary Input => _Input_ ??= new(_Input.ToDictionary(X => X.Type, X => X.Amount));

    void OnValidate() => _Input_ = null;
}
```