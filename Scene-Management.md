Scene Management is very important in Unity.

### How Scenes work
Each scene basically functions as its own independent game, so most things are not preserved between scenes. However, [playerprefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html) and other things written to the disk (like saves) are preserved. See the [Unity SceneManager](https://docs.unity3d.com/ScriptReference/SceneManagement.SceneManager.html) for more details on manipulating scenes in code.

### Merge Conflicts
If there are ever any [merge conflicts](https://stackoverflow.com/questions/24852116/what-exactly-is-a-merge-conflict) in a file modified by unity, they are generally very hard-impossible to resolve. As a result, we want to make sure there are never merge conflicts by generally working in scenes independent from each other and making sure to pull changes from the repository often.
