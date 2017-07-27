# FIRST INSTALL THE BLEND LIBRARY ADDON
It makes the workflow soooo much better  
https://wiki.blender.org/index.php/Extensions:2.6/Py/Scripts/Import-Export/Blend_Library

## Chief and other characters
The player, good guys, bad guys...

**Instance properties**  
player (any) - A potential player. Must always be present on at least 2 characters. TODO: Sort player number by property value.  
team (integer) - Optional. Overrides the default team. 0 = humans, 1 = covenant, 2 = floor, 4 = sentinels.  
squad (any) - Characters with this property will follow the player. Only works on friendlies.  
weapon (string) - AssaultRifle, PlasmaRifle, Needler, Sniper TODO: Make sure this actually works  
dead (bool) - Set by the game when the character dies. Handy for logic setups that require dead enemies.


**Dynamic spawning**  
Simply use the add object actuator and the game will figure things out so there aren't client-side duplicates. However - you _must_ spawn the group object. Generally valid network objects will start with a capital letter.

## Button
One of many re-usable assets, buttons react to any physical object with the **buttonpress** property. All characters have it by default. You can also add it to rigid-body objects to make physics-based puzzles.

**Instance properties**  
button (bool) - True when pressed, False when not pressed  
id (any) - When the player steps on a button, AI squad members will move to other buttons with the same id value.

Adding the button property to the instance enables you to create simple logic systems. Check out the sandbox for an example.

### Warthog
Currently broken in UPBGE 0.1.8  
Drive-able vehicle. The first to enter is the driver, followed by turret then passenger.

### Warthog destroyed
Destroyed version of the warthog. Can be built by the player or triggered to build with logic bricks.

**Instance properties**  
build (bool) - Make True when you want to trigger the build with logic bricks. Otherwise it will wait for the player.

TODO: Add more