**Before you read this article, make sure you know how to use the UI Editor provided by LDLib [WIKI](https://github.com/Low-Drag-MC/LDLib/wiki).**

Next follow the tutorial to create a new machine and make its UI!!

Contents
1. [Step 1: Create a machine](#step-1-create-a-machine)
2. [Step 2: Create a MBD UI Project](#step-2-create-a-mbd-ui-project)
3. [Step 3: Bind slots to containers(traits)](#step-3-bind-slots-to-containerstraits)
3. [Step 4: Use custom UI for machine](#step-4-use-custom-ui-for-machine)
4. [Demo and Download](#demo-and-download)

## Step 1: Create a machine
Let's make a furnace.

![image](https://user-images.githubusercontent.com/18493855/207226763-a5a3641a-e9d7-4f25-a537-04403ef04688.png)
1. Input from the dispenser on the left.
2. Output TOthe dispenser on the right.
3. The controller on the middle accepts coals or lava as fuels.

### Expected Custom UI: 
1. Display dispensers' slots in the UI.
2. Add a item slot and a fluid slot in the UI, which can be interacted for fuels.
3. Add a remaining fuel bar.
4. add a recipe progress bar.

### Machine Settings are as follows:
![image](https://user-images.githubusercontent.com/18493855/207228571-4e6c3dc2-7f2b-4dfd-9078-41acb6dd2267.png)
![image](https://user-images.githubusercontent.com/18493855/207228676-a83ae204-6a8d-40a6-8a13-87ace5e49953.png)

**NOTE** You don't need to set UI styles for traits, just add them. However, you still need to configure IO for item and fluid traits you add.

**IMPORTANT** To bind slots to the UI, you have to add them `slot name`.

![image](https://user-images.githubusercontent.com/18493855/207234152-1c1b8a98-1956-4ce4-8588-7811651f2d94.png)
![image](https://user-images.githubusercontent.com/18493855/207234294-8f0e6b9f-0a29-49c1-aed4-442dc0e8c454.png)
![image](https://user-images.githubusercontent.com/18493855/207234488-627f70b1-e0a0-4336-8064-13ae9cc52cf7.png)
![image](https://user-images.githubusercontent.com/18493855/207234798-2d8192cf-b0f8-4eae-b174-4fbac2244aea.png)

Then, adjust its pattern. Make the left one to input only and set its slotname with `input`. Similarly, set the right one to output only and set its slotname with `output`.

![image](https://user-images.githubusercontent.com/18493855/207250878-b341c79d-d7b4-41fc-a5e8-746ef41ee688.png)
![image](https://user-images.githubusercontent.com/18493855/207251307-cf9bbf1c-20e2-4bd9-88fa-0ae6b367910f.png)



Create a new Recipe Map. rename it `ui_editor_furnace`. Add fuels and a recipe.

![image](https://user-images.githubusercontent.com/18493855/207230672-0695fb11-04bc-4126-a1d2-1d930e28812e.png)
![image](https://user-images.githubusercontent.com/18493855/207230848-4d087fcb-7b23-4db7-aab1-ffe42d432cec.png)
![image](https://user-images.githubusercontent.com/18493855/207230994-871c8b77-bc48-4de9-a8fa-b326b870b7bf.png)

Don't forget to select the recipemap.

![image](https://user-images.githubusercontent.com/18493855/207233604-42774faa-6314-4a4b-a012-b57c2a0560f3.png)

## Step 2: Create a MBD UI Project
Open the UI Editor. (you have to open it via blueprint table for a properly workspace).

![image](https://user-images.githubusercontent.com/18493855/207235364-2a5f1314-f2c2-4824-9938-26453da75a8f.png)

### Create a new project and build your ui.

![image](https://user-images.githubusercontent.com/18493855/207235604-6ba076d5-aa0b-4532-b292-1904a74d475f.png)

### Add the player inventory.
1. You can use the built-in Player Inventory which is provided by `Custom Tab`. It's slots have already been bound to the player inverntory.

![image](https://user-images.githubusercontent.com/18493855/207236072-d58de4f1-0993-47b2-bae9-1518355c005b.png)

2. Besides, you add a new slot, and set it `id` like `player_inv_{index}`, `index` here refers to the index of the player inventory. So, lets try to add another slot to display the contents of the first slot in inventory.

![image](https://user-images.githubusercontent.com/18493855/207237186-ea8b2502-c5c5-45af-b5a2-e6f74d86002d.png)
![image](https://user-images.githubusercontent.com/18493855/207237339-18386e10-4389-4d8a-8b26-1c28aa8f09d5.png)

### Add fuel slots
Then we add fuel slots (coal slot and lava slot).

![image](https://user-images.githubusercontent.com/18493855/207238241-92a79524-04a1-4065-90b3-214935b7f02e.png)
1. Item Slot
2. Fluid Slot

We decorate the fluid tank a little bit.

![image](https://user-images.githubusercontent.com/18493855/207239045-857a417a-6952-407a-8bbe-915f52b9e402.png)
1. Set a gray color texture as its background
2. Disable amount rendering
3. Add a green color frame texture as a overlay.

### Add input / output slots
Then we add input / output slots which are from dispensers. Because a dispenser has 9 slots, we add 18 slots for the input and the output.

![image](https://user-images.githubusercontent.com/18493855/207240133-a258c75b-ec5b-4a6e-ae14-4e18daafd9c9.png)
**TIPS: You can use copy/paste/align, group to help you setup layout quickly**

After adding slots, we also can add `label` to introduce them.

![image](https://user-images.githubusercontent.com/18493855/207241927-21ce1eb3-e484-4988-817a-b0198338abd9.png)

Then we add localizied lang entries.

![image](https://user-images.githubusercontent.com/18493855/207242115-5539c370-af9b-478c-ac64-b470fc8bd74b.png)

Dragging them to labels' content.

![image](https://user-images.githubusercontent.com/18493855/207242472-fa95afc8-b425-4c17-b3ca-442230137dc7.png)

### Add a Recipe Progress Bar and a Fuel Progress Bar
Let's add two `Progress Widget` for them.

![image](https://user-images.githubusercontent.com/18493855/207243195-1a51f3ee-7a02-49cb-bb88-a140b9834429.png)

-- We tried to make a modern progress bar :)
Firstly, lets create a new `color rect texture`.

![image](https://user-images.githubusercontent.com/18493855/207243732-a6360048-c749-4dd8-8d41-b496594ed915.png)
![image](https://user-images.githubusercontent.com/18493855/207244082-76bfae4f-1399-4263-a281-d73387f9af6d.png)
1. Make it gray color.
2. Make its corners with 10 radius.

Secondly, copy and paste a new one, and make it red color.
 
![image](https://user-images.githubusercontent.com/18493855/207244525-4d501614-6194-4976-86f2-c5f5c8e69f52.png)

Then, create a `Progress Texutre`

![image](https://user-images.githubusercontent.com/18493855/207243689-52f04ebe-2dfc-42a6-bc35-defba10376e0.png)
![image](https://user-images.githubusercontent.com/18493855/207244729-6b995b9a-d6d3-4aa2-b18a-226f2d906585.png)
1. Set its direction (`LEFT_TO_RIGHT`).
2. Set progress textures to what we created abvoe.

Finally, use it as the progress texture.
![image](https://user-images.githubusercontent.com/18493855/207245294-610b9b38-bcd8-4f66-83d1-a7631e0c30d6.png)

## Step 3: Bind slots to containers(traits)
### Bind traits

Binding machine `traits` to slots is not that hard, just by setting slots' `id` to the traits' corresponding `slotName`

For example, we have added a item trait and a fluid trait with name `item_1` and `fluid_1`. So we can just set our item slot and fluid slot to have the same `id`.

Here's an easier way to know which traits have slotnames. You can add traits definition files like this.

![image](https://user-images.githubusercontent.com/18493855/207246846-f2d59a11-f08d-4f05-952a-d2687b44e98e.png)
![image](https://user-images.githubusercontent.com/18493855/207248174-092095dc-75b9-41f2-a3ec-f8ffb4ccb49e.png)
1. Left column refers to slotName found in traits.
1. Right column refers to how many widgets are using it as their `id`.

You can set them directly to the widget by dragging.

![image](https://user-images.githubusercontent.com/18493855/207248820-c8279631-10ad-4fe7-940e-c82eca9c145d.png)

Then, lets set `p1`, `f1` for two progress widgets and set `item_1` and `fluid_1` for slots.

### Bind containers
Thanks to the new magic, if you are using UI Ediotr, you can proxy and bind containers which is belong to the block in the structure.
Which means, you can monitor containers of other blocks in the controller gui. So far, mbd just allow you proxy and display containers of `item`, `fluid` and `forge energy`.

Remember we set the slotName (`input` and `output`) for dispenser [earlier](#machine-settings-are-as-follows), and now we're using it.
1. For `item` and `fluid`, the binding id is `{slotName}_{index}`, index refer to the index of its inner container.
2. For `forge energy`, the binding id is `{slotName}`.
so, we just name all input slots with id (e.g. `input_0`, `input_1`, ...), and all output slots with id (e.g. `output_0`, `output_1`, ...).
Unfortunately, you have to set them manually so far.

![image](https://user-images.githubusercontent.com/18493855/207254187-f80024ee-dd13-4ec5-8327-ff405273fbd6.png)

## Step 4: Use custom UI for machine
Thank goodness you've done most of the setup. Finally, don't forget to save your project.

![image](https://user-images.githubusercontent.com/18493855/207254794-f407e6ac-e797-4380-bc66-551893c0ab4f.png)

I just saved it under the ui folder and nameed it as `ui_eidtor_furnace`

Last step, set your machine to use the project you saved.

![image](https://user-images.githubusercontent.com/18493855/207255032-06a74b72-4ee4-4d43-9f67-56ca2493bc53.png)
![image](https://user-images.githubusercontent.com/18493855/207255124-0fb7a8e8-519c-4cbf-9073-8764679fbcb2.png)

save everythings, open your controller.

## Demo and Download
Look at our machine. Isn't it awesome? You can also download all my files as an example.

![mbd_machine_demo](https://user-images.githubusercontent.com/18493855/207268006-96740005-8a21-4f7c-82e6-9a6dcb3b1e52.gif)

Download: [ui_editor.zip](https://github.com/Low-Drag-MC/Multiblocked/files/10216484/ui_editor.zip)


