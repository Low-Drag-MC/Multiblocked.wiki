Multiblocked provides a number of events through which you can customize logic with them.

We assume you already know how KubeJS events subevent.
An intuitive example is shown in the provided `ebf_recipe.js`:
```javascript
// register event for a specific machine.
let subID = ebfDefinition.getID() // "mbd.ebf"
onEvent(`mbd.setup_recipe.${subID}`, event => {
    let recipe = event.getRecipe(); // get recipe found (matching IO requirement).
    let recipeLogic = event.getRecipeLogic(); // get RecipeLogic
    let temp = recipe.getData("temperature") // get custom data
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

### Events
All events can be found here: [events](https://github.com/Low-Drag-MC/Multiblocked/tree/main/src/main/java/com/lowdragmc/multiblocked/api/kubejs/events)

We just a brief description of what the event does. For parameters, see the Java code.

| Java | KubeJS | descrption | cancelable |
| :-----| :---- | :---- | :-----|
| DropEvent | mbd.drop | add drops while breaking | disable drops of machine itself and its container's contents |
| DynamicPatternEvent | mbd.dynamic_pattern | dynamically set the structure pattern of the machine according to the environment. (could create a new Pattern via `MbdFactoryBlockPattern`) | never formed |
| NeighborChangedEvent | mbd.neighbor_changed | fired while neighbor blocks changed | - |
| OutputRedstoneEvent | mbd.neighbor_changed | fired while neighbor blocks changed | - |
| NeighborChangedEvent | mbd.output_redstone | redstone emmit | - |
| PartAddedEvent | mbd.part_added | part block added as a part of a formed structure | - |
| PartRemovedEvent | mbd.part_removed | fired while part block is removed from a structure | - |
| ReadInitialDataEvent | mbd.read_initial_data | receive initial data from server | - |
| WriteInitialDataEvent | mbd.write_initial_data | send initial data to remote | - |
| ReceiveCustomDataEvent | mbd.receive_custom_data | receive data from server (send data call `component.writeCustomData()`) | - |
| NeighborChangedEvent | mbd.neighbor_changed | fired while neighbor blocks changed | - |
| NeighborChangedEvent | mbd.neighbor_changed | fired while neighbor blocks changed | - |