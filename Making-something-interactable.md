An interactable is capable of doing several things:
- Displaying a command or multiple to choose from
- Displaying dialog text associated with that command
- Displaying a pop-up image
- Warping the player to a new scene
- Executing a custom script, either every time a command is clicked, or per command

## Node setup
The most basic form an interactable must take is this: an **Area2D** node with the **Interactable.gd** script attached, and a **CollisionPolygon2D/CollisionShape2D** node as a child of it to define the shape of where you can click.
```
Area2D (Interactable.gd)
└── CollisionPolygon2D
```
In the Scene dock, press the "**Add Child Node**" button (that looks like a **+**) and search for the **Interactable** node and add it to the scene (under the hood, the engine creates an Area2D with the Interactable.gd script automatically attached for you).

![image](https://github.com/user-attachments/assets/6adc2123-7be0-48e3-a343-8637bfc1b978)

Where you place this Interactable in your object's structure depends on how you will want to organize your scene. Setting the Interactable as the root node of an object should probably be the convention, since having it deeply nested is more tedious to select and edit.

For example, you could add a Sprite and StaticBody2D as children of the Interactable, or you could set the Interactable to be a child of those instead, but then you'd have to travel further down in the tree to select and edit its resource.

### Generating a CollisionPolygon2D
Creating a shape for a sprite by hand can be rather slow, especially for numerous objects, so here's a pro tip: add a Sprite to your Interactable, select it, then in the viewport toolbar, click on the Sprite button to open the dropdown menu and select "Create CollisionPolygon2D Sibling".

![image](https://github.com/user-attachments/assets/aea70661-c820-422a-b6b5-e9d47a96ff6b)

This will open up a preview window where you can tweak the level of simplification and margin of the generated shape. Generally, it should be shrunk by 2px.

![image](https://github.com/user-attachments/assets/8c468bde-ca0a-4bc3-b035-3ae166922f7a)

Once its created, you can then manually edit any points to better fit the sprite.

![image](https://github.com/user-attachments/assets/2dd1e121-528d-40fd-9c4c-b0d395776c47)

***

## Adding commands

todo