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

The events which are on non-gameobjects can still be defined as static and resetting them is done via Atesh's Application Play/Edit mode events system which is described in the rest of this document.

