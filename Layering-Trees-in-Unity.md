This is a page with instructions on how to create large areas of trees that are layered correctly using the Tile Palette tool, Sorting Layer and Order in Layer settings. This process avoids having potentially thousands of individual tree objects and instead groups the trees into manageable layers.

Steps:
1. If not created, make a new Tilemap. Call it something like Trees_Back_01. With this Tilemap selected > Inspector > Tilemap Renderer > Additional Settings open the Sorting Layer dropdown. 
If no "Trees" layer click "Add sorting layer...".
Press the + symbol and name the Layer "Trees_Behind".
Go back to the Tilemap layer and select "Trees_Behind" under Sorting Layer. Set Order in Layer to 0.

2. Using the Tile Palette tool > Trees and Rocks palette, create one horizontal line of trees. It doesn't matter in these back layers if they overlap with each other a little bit as they will be half covered by additional Tree Layers. 
3. Duplicate this layer, drag it forward, and move it left or right to avoid repetition. Name this layer something like Trees_Back_02.
4. With this layer selected, change the Sorting Layer to Trees_Behind and the Order in Layer to 1.
5. Repeat this process with as many Tree Layers as necessary, using the same Sorting Layer and increasing the Order in Layer for each new Tilemap.
6. You can go back into to each individual Tree Layer and delete trees and add in new ones as necessary.


Tips to avoid trees overlapping in weird ways (e.g. stumps in front of tree tops):
* Keep the trees lined up along one line where possible. 
* Remember to differentiate tree layers into Trees_Behind and Trees_InFront Sorting Layers so that trees closer to the camera than the character will allow the character to partially disappear behind them. These Sorting Layers use separate Order in Layer settings, so each new Sorting Layer can start from 0.
* If you had a huge amount of trees to sort (e.g. in the Forest scene), it may be worthwhile adding more Sorting Layers e.g. Trees_Group_1, Trees_Group_2, Trees_Front. This is so that you don't end up with 300 different Order in Layers to keep track of. 

Render settings:
The Tilemap Renderer Detect Chunk Culling Bounds settings will be set to Auto by default when you create a new Tilemap. Sometimes this is fine, but often it means that as you move the character around you will see chunks of trees appearing and disappearing on the edge of the screen.
To fix this, the Detect Chunk Culling Bounds setting needs to be set to Manual and the Chunk Culling Bounds need to be increased. Setting X, Y, and Z value to 1 fixed the problem in the Campsite scene, unsure if these values will need to be different in other Scenes.
