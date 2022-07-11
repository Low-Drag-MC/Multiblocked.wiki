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
        .data({ temperature: 1300 })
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
    let temp = recipe.getData().getInt("temperature")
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