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
