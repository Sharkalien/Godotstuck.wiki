To-do

## Basic tree structure
A room scene must consist of at least these four nodes:
1. A **Node2D** or **YSort** as the root node
2. A **Player** scene instance
3. A **RemoteTransform2D** as a child of the **Player**
4. A **Camera2D**

> [!WARNING]
> The Player scene and Camera2D <u>**MUST**</u> be direct children of the root node.

The tree should look like this at its simplest:

```
Node2D || YSort
├── Player
│   └── RemoteTransform2D
└── Camera2D
```

![tree structure](https://github.com/user-attachments/assets/0a8ae423-9547-4bbf-b15a-27bfcd732d78)

You will normally want to use a **YSort** node as the root of the scene to make the player walk in front of or behind objects depending on their Y axis positions (how far up or down they are on the screen). There are some cases where you do not need to do this, however, so using a plain **Node2D** instead would suffice.

The **RemoteTransform2D** is used to synchronize the camera's position with the player. You will have to assign the remote path to the camera in the Inspector dock.