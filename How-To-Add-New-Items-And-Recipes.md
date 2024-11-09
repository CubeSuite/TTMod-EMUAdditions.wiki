# How To Add New Items And Recipes

In this tutorial, you'll learn how to create a new items (`ResourceInfo`) and recipes (`SchematicsRecipeData`) using EMUAdditions. I'll be showing the code I used to add the 'Electric Engine' item from my mod 'Better End Game'.

Adding new items to the game works by cloning an existing item and then tweaking some of it's members so that it appears to be an entirely new item. This means that when creating your new item, you need to pick a 'parent' item to clone. When your item is on a conveyor belt / inserter claw, it will have the visuals of the parent item. Custom conveyor visuals has not been figured out yet.

## Loading A Sprite For The Item

While you can use an existing in-game sprite for your new item, it would be confusing for players, so it's better to create a new one and load it from file with [Equinox's Mod Utils](https://thunderstore.io/c/techtonica/p/Equinox/EquinoxsModUtils/).

To use your own image, first create one that's 256x256. Resolution doesn't matter too much, but any bigger than that and scaling might cause some issues, just make sure the image is a square. Next, you need to add it to your project:

1. (Optional) Create a folder in your project called 'Images' by:
   1. Right clicking the project (not the solution), in my case that's EMUAdditions
   2. Hovering over 'Add'
   3. Clicking 'New Folder'
   4. Name it 'Images'

      ![New Folder](https://camo.githubusercontent.com/8bd2433aa58cbc73a714364ed107f7b7408ed63d38c48840d6b0fac674ba8e9d/68747470733a2f2f692e696d6775722e636f6d2f586577554775692e706e67)

2. Drag your image file into that folder
3. Click the image in the solution explorer to view it's properties.
   1. If you can't see the Properties Window, press f$ to view it.
   2. If that doesn't work, go to Menu Bar > View > Properties Window.
4. In the Properties Window, change 'Build Action' to 'Embedded Resource'

   ![Build Action](https://camo.githubusercontent.com/2e8708ca238617e18146427c9f14639a92ed04aa855a0f14ff8faae5f0d3d94b/68747470733a2f2f692e696d6775722e636f6d2f5173304e4b52542e706e67)

## Registering The New Item

In your mod's `Awake()` function, call `EMUAdditions.AddNewResource()` and pass it a new instance of `NewResourceDetails`:

```csharp
using EquinoxsModUtils;

const string electricEngineName = "Electric Engine";

void Awake(){
    EMUAdditions.AddNewResource(new NewResourceDetails(){
        parentName = EMU.Names.Resource.RelayCircuit,
        name = electricEngineName,
        description = "",
        craftingMethod = CraftingMethod.Assembler,
        craftTierRequired = 2,
        fuelAmount = 0,
        headerTitle = "Intermediates",
        subHeaderTitle = "Prime Components",
        maxStackCount = 500,
        sprite = EMU.Images.LoadSpriteFromFile("BetterEndGame.Images.Items.ElectricEngine.png"),
        sortPriority = 17459, // See Notes below code block
        unlockName = "Prime Components"
    });
}
```

**Notes:** 
- The path to your image is: {Default Namespace}.{Folder Path}.{Image Name Including Extension}
- `sortPriority` determines where the item appears in the inventory after sorting. I haven't tested non-unique sort priorities yet, so I recommend choosing a high random number like 17459

## Giving It A Recipe

Your new item is now in the game, but there's no way to access it without a new `SchematicsRecipeData` to craft it. Let's add that next by calling `EMUAdditions.AddNewRecipe()` and passing it a new instance of `NewRecipeDetails`:

```csharp
const string MyGUID = "com.equinox.BetterEndGame";
const string electricEngineName = "Electric Engine";

void Awake(){
    AddElectricEngineItem();

    EMUAdditions.AddNewRecipe(new NewRecipeDetails(){
        GUID = MyGUID,
        craftingMethod = CraftingMethod.Assembler,
        craftTierRequired = 2,
        duration = 120,
        sortPriority = 56284,
        unlockName = "Prime Components",

        ingredients = new List<RecipeResourceInfo>() {
            new RecipeResourceInfo() {
                name = EMU.Names.Resources.ElectricMotor,
                quantity = 2
            },
            new RecipeResourceInfo() {
                name = EMU.Names.Resources.WireSpindle,
                quantity = 8
            },
            // You can also pass these field in through a constructor
            new RecipeResourceInfo(EMU.Names.Resources.Gearbox, 8)
        },
        
        outputs = new List<RecipeResourceInfo>() {
            new RecipeResourceInfo() {
                name = electricEngineName,
                quantity = 1
            }
        }
    });
}
```

**Notes:** 
- GUID is required becasue EMUAdditions needs a unique identifier for this recipe. 
- Because of a current limitation in EMUAdditions, you cannot add two recipes that craft the same item in the same mod. Both of these recipes would have the same unique identifier.
- Craft Tiers:
  - 0: Hand-craftable
  - 1: Assembler only
  - 2: Assembler Mk2 only
- `sortPriority` determines the order of items within a `SchematicsSubHeader` in the hand-crafting UI.