# FIRST INSTALL THE BLEND LIBRARY ADDON
It makes the workflow soooo much better  
https://wiki.blender.org/index.php/Extensions:2.6/Py/Scripts/Import-Export/Blend_Library

## Dynamically spawning enemies and other stuff
Simply use the add object actuator and the game will figure things out so there aren't client-side duplicates. However - you _must_ spawn the group object. Generally valid network objects will start with a capital letter.

## Button
One of many re-usable assets, buttons react to any physical object with the **buttonpress** property. All characters have it by default. You can also add it to rigid-body objects to make physics-based puzzles.

**Properties**  
button (bool) - True when pressed, False when not pressed  
id (any) - When the player steps on a button, AI squad members will move to other buttons with the same id value.

Adding the button property to the instance enables you to create simple logic systems. Check out the sandbox for an example.

TODO: Add more