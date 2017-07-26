Doors should be at least 2x player height. Rooms at least 3x.

Consider making a re-usable snapping tileset instead of modeling levels by hand. This will incur extra overhead from draw calls, but we can optimize that later.

Make sure collision masks are correct on any object you create. See [[Collision masks]].

Each level requires two navigation meshes.  
* One for characters named **Navmesh**
* One for the camera named **Navmesh_camera**

A nice height for the camera navmesh is 13.0 units above the character, but that can be changed depending on the angle you want.

When starting a new level I recommend copying the sandbox and going from there. The blend library addon is already set up and most spawn-able objects are already linked to non-visible layers. Delete whatever you don't need.

For multiplayer to work: There needs to be at least two character instances marked with the **player** property.

Logic bricks get kinda tricky with networked multiplayer. Need to write more on this. Basically you'll have to work from certain predefined properties and scripts while being really careful not to cause sync errors.