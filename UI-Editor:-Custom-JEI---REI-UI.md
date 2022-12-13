**Before you read this tuto, make sure you have finished last [tuto](https://github.com/Low-Drag-MC/Multiblocked/wiki/UI-Editor%3A-Customize-the-machine-UI/_edit).**

Next follow the tutorial to make JEI/REI UI for previous machine.

Contents
1. [Step 1: Setup Recipe UI Name](#step-1-setup-recipe-ui-name)
2. [Step 2: Make a recipe UI](#step-2-make-a-recipe-ui)
3. [Step 3: Bind slots to ingredients](#step-3-bind-slots-to-ingredients)
3. [Step 4: Use custom UI for RecipeMap](#step-4-use-custom-ui-for-recipemap)
4. [Demo and Download](#demo-and-download)

## Step 1:  Setup Recipe UI Name
Reopen the `RecipeMap` which we have created. Then set ingredients' `ui name`.

![image](https://user-images.githubusercontent.com/18493855/207383391-90d1d81f-d159-4ec7-a186-3b95fe8422ac.png)
![image](https://user-images.githubusercontent.com/18493855/207384959-434516a4-57f6-46ec-94ba-55aafd876313.png)
![image](https://user-images.githubusercontent.com/18493855/207384549-92b8cb79-b309-48b9-b273-e330c2d18239.png)


## Step 2:  Make a recipe UI

Firstly, lets open the project we created before.

Delete the widgets we don't need, here we just keep the fuel progress and the I/O slots.

![image](https://user-images.githubusercontent.com/18493855/207385306-367294d0-64a3-49bf-84c7-a722d6f9bae6.png)

## Step 3: Bind slots to ingredients

Similarly, we can set slots' `id` to the ingredients' corresponding `ui slot name`

Also, an easier way to know which ingredients have `ui slot name`. You can add `RecipeMap`files like this.

![image](https://user-images.githubusercontent.com/18493855/207385891-a84231c1-8280-468a-8e21-ecc3b44412ac.png)
![image](https://user-images.githubusercontent.com/18493855/207385918-63fb9c29-41ef-4238-846f-2791af600e9e.png)
1. Left column refers to slotName found in ingredients.
1. Right column refers to how many widgets are using it as their `id`.

Then, drag them to slots.

![image](https://user-images.githubusercontent.com/18493855/207386622-224b3665-6526-4fb9-8a35-03ca1a3014ad.png)
![image](https://user-images.githubusercontent.com/18493855/207386684-728fa097-a8d8-494f-adca-22845f1f7193.png)

Finally, don't forget to save your project as a **new project**. Let's save it as `ui_editor_furnace_jei.mbdui`

![image](https://user-images.githubusercontent.com/18493855/207387208-8969c275-5346-4d73-adfe-b30c1d84dad3.png)

## Step 4: Use custom UI for RecipeMap

Last step, set your recipemap to use the project you saved.

![image](https://user-images.githubusercontent.com/18493855/207387519-bba2f835-e7cd-45b7-8c9d-57b02101f89d.png)

save everythings, **reload your game**.

## Demo and Download
Lets check JEI's categories. Really Cool! You can also download all my files as an example.

![image](https://user-images.githubusercontent.com/18493855/207389594-347d2eb3-ef63-4ebb-957f-86b851d40549.png)

[ui_editor_jei.zip](https://github.com/Low-Drag-MC/Multiblocked/files/10220038/ui_editor_jei.zip)


