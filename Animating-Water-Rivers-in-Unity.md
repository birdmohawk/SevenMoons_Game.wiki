This is a page with steps on how to animate the water frames using the Animator and Tilemap Renderer in Unity.

1. Make a new Tilemap for your base tiles (grass, flowers, water) - name it something like RiverBase_1.
2. Fill this with tiles from the Tile Palette. When placing water tiles ONLY USE ONE SET of the water tiles. Do not mix the tiles.
3. Once you have finished, duplicate this layer and name it something like RiverBase_2.
4. On RiverBase_2, go over the water tiles with the other set.
5. Drop the "WaterAnimation" controller onto RiverBase_1, and "WaterAnimation_Opposite" controller onto RiverBase_2 (or vice versa). These controllers are found in Animations > Areas.
6. Press play + test. The water should switch between the two frames.

Issues:
If you find that nothing happens open the WaterAnimation + WaterAnimation_Opposite controllers in the Animator and ensure that the WaterRunning + WaterRunning_Opposite animations are assigned correctly in the Motion section of the Inspector.