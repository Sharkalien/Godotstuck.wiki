To-do
# Basic tree structure
A room scene must consist of at least these four nodes:
1. A Node2D as the root node
2. A Player scene instance
3. A RemoteTransform2D as a child of the Player
4. A Camera2D

> [!WARNING]
> The Player scene and Camera2D <u>**MUST**</u> be direct children of the Node2D root node.

The tree should look like this at its simplest:

```
Node2D
├── Player
│   └── RemoteTransform2D
└── Camera2D
```

![tree structure](https://github.com/user-attachments/assets/0a8ae423-9547-4bbf-b15a-27bfcd732d78)

The RemoteTransform2D is used to synchronize the camera's position with the player.
