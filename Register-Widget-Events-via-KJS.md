**Before you read this tuto, make sure you have finished last [tuto](https://github.com/Low-Drag-MC/Multiblocked/wiki/UI-Editor%3A-Customize-the-machine-UI/_edit).**

You may be confused about what the button and other widgets in the ui editor are for. 
Don't worry, this tutorial will guide you through using them.

We will make a trash can that can record the marked items.
Click the button to empty the inventory of the same items as the mark.

Contents
1. [Step 1: Create a trash can](#step-1-create-a-trash-can)
2. [Step 2: Make a UI](#step-2-make-a-ui)
3. [Step 3: Use custom UI](#step-3-use-custom-ui)
4. [Step 4: Add a KJS script](#step-4-add-a-kjs-script)
5. [Demo and Download](#demo-and-download)

## Step 1: Create a trash can
Because this is a simple block, we make a `part` directly for convenience.

![image](https://user-images.githubusercontent.com/18493855/207638677-0a8bdea2-97ec-4e1b-991c-597b2023e50a.png)

![image](https://user-images.githubusercontent.com/18493855/207639106-13635bf9-eaa2-4461-a70b-002f78b66c4e.png)

![image](https://user-images.githubusercontent.com/18493855/207639162-15dc7b56-de69-4d70-a1bf-ac31ee617c13.png)

And then lets add 9 slots as item filters.

![image](https://user-images.githubusercontent.com/18493855/207639397-a3034495-6faa-46a3-9de9-af75b88429fc.png)

![image](https://user-images.githubusercontent.com/18493855/207640184-e545ef2d-4eb6-43ef-a338-d8dc4ef63195.png)
1. Because its not a real slot, we make it `NONE`
2. Add their slot name like `filter_{index}`

## Step 2: Make a UI
I'm not going to go over how to make UI here, here its a simple ui.

**Note that because because we are making filter slots, we use `phantom slot` instead of common slot**

![image](https://user-images.githubusercontent.com/18493855/207641739-c2775d81-6e01-4cf0-8018-caccd48f0e69.png)


### Phantom Slots

Phantom Slot allows users to set content by dragging items. 

Because we're just setting a filter, we can set it's `maxStackSize` to 1 (or you can adjust the item count by left/right-click).

![image](https://user-images.githubusercontent.com/18493855/207645134-910b77e2-470b-4fbe-9f69-42a5a6c93493.png)

Bind slots' id with `filter_{index}`

![image](https://user-images.githubusercontent.com/18493855/207642176-ad92ffb3-456d-4507-a0fb-20e017ca2dd8.png)

### Button
We want the user to be able to use the shift key to decide how many items to be removed when it is clicked, so we add some tooltips.

![image](https://user-images.githubusercontent.com/18493855/207642815-546428f0-2cef-444d-ab77-784e5c31d23d.png)

Bind button `id` with `clear_button`

![image](https://user-images.githubusercontent.com/18493855/207642404-3852dffe-4ba7-431e-917c-0be46a54b3c2.png)

### Label

After that, let's add a `label` to keep track of how many items have been removed.

Bind label `id` with `count_label`

![image](https://user-images.githubusercontent.com/18493855/207643526-80ea845a-d7ca-4a8e-b172-08346c294b6b.png)

Save our ui project.

## Step 3: Use custom UI

Set our trash can to use the project we saved.

![image](https://user-images.githubusercontent.com/18493855/207644155-f3faaccb-1532-4c4d-8292-158d128f3aa5.png)

## Step 4: Add a KJS script

Since all logic only need to be executed on the server side, we just make a `server script`.

We can search widgets by id, you can use [regex](https://regexr.com/) to match it.
1. `modularUI.getFirstWidgetById()` (return the first widget found or `null`)
2. `modularUI.getWidgetsById()` (return a list of widgets).

I suppose you can understand the kjs script below, or you might need to spend more time learning kjs at first.

```javascript
const ItemStack = java('net.minecraft.world.item.ItemStack')

onEvent('mbd.create_ui.mbd.trash_can', event => {
    let component = event.getComponent(); // get machine
    let modularUI = event.getModularUI(); // get modular UI

    let button = modularUI.getFirstWidgetById("^clean_button$"); // get first widget by id (match regex)
    let label = modularUI.getFirstWidgetById("^count_label$"); // get first widget by id (match regex)
    let slots = [];

    // find and store all phantom slots.
    for (let slotIndex = 0; slotIndex < 9; slotIndex++) {
        let phantomSlot = modularUI.getFirstWidgetById(`^filter_${slotIndex}$`);
        slots.push(phantomSlot);
    }

    // register button onClicked event;
    button.setOnPressCallback(cd => {
        if (!cd.isRemote) { // actually, its unnecessary to check isRemote, because its a server script.
            let inventory = modularUI.entityPlayer.getInventory(); // player inventory
            let invSize = inventory.getContainerSize(); // inventory size

            for (let invIndex = 0; invIndex < invSize; invIndex++) {
                let invItemStack = inventory.getItem(invIndex); // get inventory's item
                if (invItemStack.isEmpty()) continue;  // not empty
                // check whether it has been marked
                for (let phantomSlot of slots) {
                    let slotItemStack = phantomSlot.getHandle().getItem(); // get phantom item
                    if (ItemStack.isSame(invItemStack, slotItemStack)) { // find it, remove it.
                        // update removed count
                        if (component.persistedData == null) {
                            component.persistedData = {'count': invItemStack.getCount()};
                        } else {
                            component.persistedData['count'] = component.persistedData['count'] + invItemStack.getCount();
                        }
                        component.markAsDirty(); // notify machine to save data

                        // remove items from inventory
                        inventory.removeItem(invItemStack);

                        // if not shift click, then only remove one itemstack per clicking.
                        if (!cd.isShiftClick) {
                            return;
                        }

                        break;
                    }
                }
            }
        }
    });

    // register label dynamic text event
    label.setTextSupplier(() => {

        if (component.persistedData == null) {
            return "0";
        } else {
            return `${component.persistedData['count']}`;
        }
    });

})

// Make the trash will not drop the contents of the filter slot when it is broken.
onEvent('mbd.drop.mbd.trash_can', event => {
    event.cancel();
    let drops = event.getDrops();
    let component = event.getComponent();
    drops.clear();
    drops.add(component.getDefinition().getStackForm());
})
```

## Demo and Download

Awesome!

![mbd_kjs_demo](https://user-images.githubusercontent.com/18493855/207651250-080fe527-2617-4c08-8bb0-e11c40bb9eae.gif)

[trash_can.zip](https://github.com/Low-Drag-MC/Multiblocked/files/10229608/trash_can.zip)
