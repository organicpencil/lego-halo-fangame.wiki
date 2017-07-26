Omit mask 1 on anything that needs to fall through the floor.

**Static geometry**  
Group 1, Mask all (default for new objects)

**Player, AI, vehicles, rigid-body obstacles**  
Group 2, Mask 1 & 2

**Destruction effects** (these don't collide with the player)  
Group 3, Mask 1 & 3

**Triggers and buttons that don't block**  
Use the sensor type(?)

**Collision-free raycast triggers**  
Group 4, Mask 2

**Other dynamic particles**  
Group 4  
Mask 1 = collides with floor  
Mask 4 = collides with each other  
Mask 5 and nothing else = collides with nothing