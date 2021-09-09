This is a page with instructions on how to create large areas of trees that are layered correctly.

FIRST METHOD - Better/ quicker for small areas/maps, annoying for large areas (e.g. Forest)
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


SECOND METHOD - Better for large areas, or more irregular trees
1. If not created, make a new Tilemap. Call it something like Trees_Layer. With this Tilemap selected > Inspector > Tilemap Renderer > Additional Settings open the Sorting Layer dropdown.
Select the Layer "Trees_InFront".
2.Under Tilemap Renderer again, select Top Left or Top Right under Sort Order.
3. Using the Tile Palette tool > Trees and Rocks palette, create your trees. They should overlap in a way that looks natural most of the time, however some trees do end up looking awkwardly placed so you still need to be aware of where you're placing them.
4. In project files > Assets > Scripts > find SortingOrderScript. Drop this script onto your Tilemap (Trees_Layer).
5. With your Tilemap (Trees_Layer) selected, in the Inspector add a Collider2D - Polygon Colliders worked best for the Forest. Edit this Collider so it is positioned in front of trees that the Character should appear in front of/not disappear behind. Set this Collider to Is Trigger.
6. Repeat step 5 by adding and editing as many Colliders as needed to your Tilemap. When the Character enters these Colliders the Sorting Layer on the Tilemap will change to Trees_Behind, behind the Character.

Render settings:
The Tilemap Renderer Detect Chunk Culling Bounds settings will be set to Auto by default when you create a new Tilemap. Sometimes this is fine, but often it means that as you move the character around you will see chunks of trees appearing and disappearing on the edge of the screen.
To fix this, the Detect Chunk Culling Bounds setting needs to be set to Manual and the Chunk Culling Bounds need to be increased. Setting X, Y, and Z value to 1 fixed the problem in the Campsite scene, unsure if these values will need to be different in other Scenes.
