You may want to change the structure of the multi-block when the recipe is completed, for example by giving the multi-block a chance of being contaminated resulting in a loss of efficiency or something.
Here's an example of modifying the multiblock structure when the recipe is complete (of course, you can also use other kubejs events to modify the multiblock when it's not running)
```js
onEvent("mbd.recipe_finish.tester.updatable", event => {
    let recipeLogic = event.getRecipeLogic()
    let block = Block.getBlock('minecraft:netherite_block')
    for (var pos in recipeLogic.controller.getMultiblockState().getCache()) {
        var blockCurrent = recipeLogic.controller.self().getLevel().getBlockState(pos).getBlock()
        recipeLogic.controller.self().getLevel().setBlock(pos, Block.getBlock('minecraft:air').defaultBlockState(), 2)
    }
})
```