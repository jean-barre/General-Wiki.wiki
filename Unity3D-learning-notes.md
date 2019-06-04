### Collaboration
A user friendly **Collaborate** option of Unity provides versioning through the editor cloud. It is preferred to Git for many users since it is simpler to use than Git itself. Will it remain free for long?  
A plugin called [**Github for Unity**](https://assetstore.unity.com/packages/tools/version-control/github-for-unity-118069) integrates a user interface for Git versioning in the editor. If configured, it also manages large file storage (Git LFS 2.0).

### General
It is a good habit to store every scenes in a directory called **_Scenes** in the Assets.

### 2D Games
- The background is a Shader applied to a specifically created Material. This material is then set as component to a 3D Asset Quad. A background overlay can be set using a Sprite as Quad's child.
- Best practice is to use different layers (background and foreground).
- The player is a Sprite dragged in the project. A C# script is assigned to it in order to set the initial position of this player.
