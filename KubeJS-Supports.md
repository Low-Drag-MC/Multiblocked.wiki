## Adding Recipes

NOTE: This section only applies for Multiblocked in 1.18.2 (Version > 0.8).

```javascript
onEvent('recipes', event => {
    event.recipes.multiblocked.multiblock("coal")
        .inputItem(Item.of("diamond_axe").ignoreNBT())
        .inputItems("minecraft:diamond", "minecraft:apple")
        .inputFluid("minecraft:lava")
        .outputItem("apple")
        .outputFE(100)
        //Switch on the perTick/chance for incoming ingredients,
        //any ingredient will have perTick/chance applied as the
        //switch.
        .setChance(0.1)
        .setPerTick(true)
        .outputMana(100)
        .outputStress(100)
        .inputItem(Ingredient.of("#forge:rods").withCount(2))
        .setChance(1)
        .setPerTick(false)
        //All gas/infuse/pigment use a same set of input structure
        //.inputGas({ type: "mekanism:hydrogen", amount: 1000 })
        //Recipe conditions
        .thunder(1)
        .dimension("minecraft:nether")
        .biome("minecraft:plains")
        .yLevel(1, 10)
        //Text
        .text("sussy baka")
        //Data
        .data({ sus: true })
        .duration(100)
})
```

## Event
Multiblocked provides a number of events through which you can customize logic with them.

We assume you already know how KubeJS events subevent.
An intuitive example is shown in the provided `ebf_recipe.js`:
```javascript
// register event for a specific machine.
let subID = ebfDefinition.getID() // "mbd.ebf"
onEvent(`mbd.setup_recipe.${subID}`, event => {
    let recipe = event.getRecipe(); // get recipe found (matching IO requirement).
    let recipeLogic = event.getRecipeLogic(); // get RecipeLogic
    // get custom data
    // use recipe.data.get("temperature") in 1.18.2 due to changes
    let temp = recipe.getData("temperature") 
    if (temp != null) {
        if (temp > 1000) {
            // console.info(`ebf recipe cancel, ${temp} < 1000`)
            event.cancel(); // cancel to block this recipe setup.
        }
    }
})
```

Multiblocked's events generally consist of a prefix event name and a machine ID.
`mbd.setup_recipe` is the event name here, and `${subID}` is the id of that machine.

if you subscribe event without `subID`, the logic will fired for all multiblocked machines:
```javascript
onEvent(`mbd.setup_recipe`, event => {

})
```

## List of Events
All events can be found here: [events](https://github.com/Low-Drag-MC/Multiblocked/tree/main/src/main/java/com/lowdragmc/multiblocked/api/kubejs/events)

We just a brief description of what the event does. For parameters, see the Java code.

| Java | KubeJS | Descrption | Cancelable | Side |
| :-----| :---- | :---- | :-----| :-----|
| DropEvent | mbd.drop | add drops while breaking | disable drops of machine itself and its container's contents | SERVER |
| DynamicPatternEvent | mbd.dynamic_pattern | dynamically set the structure pattern of the machine according to the environment. (could create a new Pattern via `MbdFactoryBlockPattern`) | never formed | SERVER |
| NeighborChangedEvent | mbd.neighbor_changed | fired while neighbor blocks changed | - | SERVER |
| OutputRedstoneEvent | mbd.output_redstone | redstone to emmit | - | SERVER |
| PartAddedEvent | mbd.part_added | part block added as a part of a formed structure | - | SERVER |
| PartRemovedEvent | mbd.part_removed | fired while part block is removed from a structure | - | SERVER |
| ReadInitialDataEvent | mbd.read_initial_data | receive initial data from server | - | SERVER |
| WriteInitialDataEvent | mbd.write_initial_data | send initial data to remote | - | SERVER |
| ReceiveCustomDataEvent | mbd.receive_custom_data | receive data from server (send data call `component.writeCustomData()`) | - | SERVER |
| RecipeFinishEvent | mbd.recipe_finish | fired while recipe finish | - | SERVER |
| SetupRecipeEvent | mbd.setup_recipe | fired while a recipe found before execute | block execution | SERVER |
| RightClickEvent | mbd.right_click | fired while player right click the machine | block gui opening and formed checking by click | SERVER |
| StatusChangedEvent | mbd.status_changed| fired while status changed | block status changed | SERVER |
| StructureFormedEvent | mbd.structure_formed | fired while structure formed | - | SERVER |
| StructureInvalidEvent| mbd.structure_invalid| fired while structure invalid | - | SERVER |
| UpdateFormedEvent | mbd.update_formed | fired each tick while structure formed | - | SERVER |
| UpdateRendererEvent | mbd.update_renderer | update current renderer, you can other renderer here | - | CLIENT |
| UpdateTickEvent | mbd.update_tick | fired each tick | - | SERVER |