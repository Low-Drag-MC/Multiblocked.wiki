This page mainly covers MBD's visual editor. To see how to use CraftTweaker for more detailed control, please see the **CT Section** (TODO).

All multiblock definitions will be saved in the folder `"./multiblocked/definition/controller/"`.

Let's demonstrate the visual editor by making an example electrolytic machine that does the electrolysis of Water.

***
### Step 1
First place down your multiblock's structure, and use the **Blueprint** right click to select the area of the structure. This will save the structure onto the **Blueprint** item.

*Tip: shift-right click to remove selected area!*

![image](https://user-images.githubusercontent.com/18493855/162574677-743e5cb1-45f9-424f-843d-b2a99eacfbe6.png)

### Step 2
Place the **Blueprint Table** down and insert the **Blueprint** into the table by simply adding the blueprint to the **Blueprint Table**'s drawer. The **Blueprint Table** is the core of MBD, you can configure nearly everything about your multiblocks through this multiblock. For how to build it, you can refer via **JEI** or use **Builder** to right-click on the controller for automatic building.

![image](https://user-images.githubusercontent.com/18493855/162575210-75cfda22-db37-432f-b46a-e50b3a43faeb.png)

### Step 3
1. Right-click the controller to open the GUI
2. `Controller Block`
3. Select `Blueprint`
4. Select which block you want the controller of the multiblock to be as well as selecting a default face for it, the facing cannot be of the Y-axis (up/down)
5. Click the button to open the visual editor

![image](https://user-images.githubusercontent.com/18493855/162575479-62ea9e32-f2d8-421e-b287-da5d013a892f.png)

### Step 4
This is where you can set up all the details of your multiblock. From the definition of the controller block, rendering, logic, recipe, and so on.

![image](https://user-images.githubusercontent.com/18493855/162576146-0d940a66-6f00-4253-a620-fcdbe17bb8b5.png)

1. `Registry Name`: controller's registry name must be unique, the format is as follows `group:name`, be sure to set it first each time you create a new multiblock.
2. `allowRotate`: whether the multiblock's controller is allowed to be rotated, and the relative position of the multiblock would be determined by the controller's front face. If disabled, the controller always faces `NORTH`, and there is no orientation restriction for formed checking.
3. `showInJei`: whether to display this multiblock in JEI.
4. `isOpaqueCube`: this is an **important** property, if your model (renderer) is not **opaque** please do not check it, otherwise it can cause render issues. Check it for better performance (face culling, etc., although not as necessary) when you are sure your model is made of complete full blocks.
5. `needCatalyst`: If `false`, the multiblock is formed automatically. Otherwise, the player would need to provide a **catalyst** and right-click the controller to trigger the multiblock to be formed. You can set the catalyst by dragging from **JEI** into `Catalyst`. *(Please note that JEI mustn't be in cheat mode)*
6. `consumeCatalyst`: If the catalyst is needed, whether to consume the catalyst (consume one).
7. `baseRenderer`: renderer for when the multiblock isn't formed. Configure the renderer by clicking the `Settings` button (refer to [Renderer Page](https://github.com/Low-Drag-MC/Multiblocked/wiki/Tutorial:-Renderer) for more details).
8. `formedRenderer`: renderer for when the multiblock is formed.
9. `workingRenderer`: renderer for when the multiblock is working.

`baseRenderer` is required, the other two fields are optional. The priority of renderers: `workingRenderer` > `formedRenderer` > `baseRenderer`. 

---------------------

![image](https://user-images.githubusercontent.com/18493855/162577826-b2068293-a27b-4c9c-94c0-68fdab863720.png)

You can check the structure formed in (1). Details of the pattern can be set here, such as candidate blocks for each position, whether to use gregtech's slice extension structure, whether to disabled rendering of certain position after the structure is formed, and so on. This setting in (2) is somewhat complex, please refer to [Pattern](https://github.com/Low-Drag-MC/Multiblocked/wiki/Tutorial:-Pattern). We don't do too much setup here, we just disable the rendering of the `Andesite` Block after the structure is formed. The Settings are as follows:

![image](https://user-images.githubusercontent.com/18493855/162578168-c208a190-5c06-4fc6-9e87-f1248cf3adb5.png)
![image](https://user-images.githubusercontent.com/18493855/162578192-b7914adf-a334-4f12-a842-a55178c8fbc2.png)

Don't forget to save pattern after setting. Press Esc to discard the changes and return to the previous page.

---------------------

S3: recipe map setup

![image](https://user-images.githubusercontent.com/18493855/162578333-cea75122-f8e6-45d2-8c60-c6bbb590e5ab.png)

As shown in (1), an `empty` `RecipeMap` (built-in `RecipeMap`) is used by default. Press the button (2) to create a new `RecipeMap`. See [RecipeMap](https://github.com/Low-Drag-MC/Multiblocked/wiki/Tutorial:-RecipeMap) for more details about `RecipeMap` editor. Our setup is as follows:

![image](https://user-images.githubusercontent.com/18493855/162579545-8d3f26e6-5b10-4bc0-b882-bc45fbdef612.png)

---------------------

F: finish

![image](https://user-images.githubusercontent.com/18493855/162578818-124d3001-1673-4ac2-bb5b-18c3b3b1e5c5.png)

You can view/copy the configuration of the multiblock here. Finally, don't forget to save the controller in (1) and press Esc to discard the changes.


***

### Step 5
Don't forget to save everything. Now, lets restart the game and see what it goes.

![tutorial1](https://user-images.githubusercontent.com/18493855/162580454-101ee9ac-375d-4dd8-ae1c-52872395f21f.gif)

