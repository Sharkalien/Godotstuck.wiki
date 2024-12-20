An interactable is capable of doing several things:
- Displaying a command or multiple to choose from
- Displaying dialog text associated with that command
- Displaying a pop-up image
- Warping the player to a new scene
- Executing a custom script, either every time a command is clicked, or per command

## Node setup
The most basic form an interactable must take is this: an **Area2D** node with the **Interactable.gd** script attached, and a **CollisionPolygon2D/CollisionShape2D** node as a child of it.
```
Area2D
└── CollisionPolygon2D
```