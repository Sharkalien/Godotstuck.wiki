## Basic tree structure
A room scene must consist of at least these four nodes:
1. A **Node2D** or **YSort** as the root node
2. A **Player** scene instance
3. A **RemoteTransform2D** as a child of the **Player**
4. A **Camera2D**

> [!WARNING]
> The Player scene and Camera2D <u>**MUST**</u> be direct children of the root node, and must not be renamed. It is fine to rename the root node, however.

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

***

## Setting boundaries
To define the space where the player can walk on in the room, add a **StaticBody2D** and a **CollisionPolygon2D** with its **Build Mode** set to **Segments** in the Inspector dock. This makes the shape act as a sort of fence, keeping the player either inside or outside of the shape's edges.

***

## Adding background music/audio
To make an audio track autoplay when you first enter a scene, attach the **Room.gd** script from the **Scripts** folder to the root node. Then drag and drop the audio file from the **Audio** folder (assuming you've already imported tracks into it) to the "Background Audio" property in the Inspector Dock.

The audio will only continue to play if the next room you transition to also has the same audio track. It will stop playing if there is no Room.gd script attached or audio track assigned.

If an audio track has been paused from a custom script, it will need to be manually resumed if the player transitions from a room to another that shares the same stopped audio track.