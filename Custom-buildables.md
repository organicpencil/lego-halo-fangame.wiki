**Step 1: Position all pieces in their fully-built state**

**Step 2: Configure physics on all pieces**  
Physics Type = Rigid Body  
Collision Bounds = Box will yield the best performance. DO NOT USE TRIANGLE MESH.  
Collision Group = 3
Collision Mask = 1 & 3

**Step 3: Parent all pieces to a central no-collision object**

**Step 4: Add them to a uniquely-named group**  
TODO: Splain this

**Step 5: Set up logic on the parent**  
Add an always sensor with pulse connected to a python module controller with _buildable.main_  
Add a string property _object_ with the value being the object that spawns when the build is finished.  
Origin/scale/rotation needs to line up on both objects.

TODO: Add screenshot of logic setup