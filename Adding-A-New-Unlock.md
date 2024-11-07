# How To Add A New Unlock

In this tutorial, you'll learn how to create a new `Unlock` to be added to the Tech Tree using EMUAdditions and utilising it with [Equinox's Mod Utils](https://thunderstore.io/c/techtonica/p/Equinox/EquinoxsModUtils/).  

- [How To Add A New Unlock](#how-to-add-a-new-unlock)
  - [Registering The New Unlock](#registering-the-new-unlock)
  - [Updating Fields Using In-Game Data](#updating-fields-using-in-game-data)
    - [Aligning The Unlock With Existing Ones](#aligning-the-unlock-with-existing-ones)
    - [Copying An Existing Sprite](#copying-an-existing-sprite)
  - [Loading A Sprite From File](#loading-a-sprite-from-file)
  - [Checking If Your Unlock Is Active](#checking-if-your-unlock-is-active)


## Registering The New Unlock

In your mod's `Awake()` function, call `EMUAdditions.AddNewUnlock()` and pass it a new instance of `NewUnlockDetails`:

```csharp
using EquinoxsModUtils;

const string myUnlockName = "My New Unlock";

void Awake(){
    EMUAdditions.AddNewUnlock(new NewUnlockDetails(){
        displayName = myUnlockName,
        description = "Description of my new Unlock",
        category = Unlock.TechCategory.Terraforming,
        requiredTier = TechTreeState.ResearchTier.Tier2,
        coreTypeNeeded = ResearchCoreDefinition.CoreType.Purple,
        coreCountNeeded = 20,
        treePosition = 50,
        dependencyNames = new List<string>(){ EMU.Names.Resources.MiningDrill },
        sprite = null
    });
}
```
**Notes:**
- It's a good idea to use a const string for the name so you can use it elsewhere with no risk of typos.
- If you don't want dependencies, you can leave that parameter. The game allows a max of two dependencies. 
- If you leave `sprite` as `null`, a default generic sprite will be shown in the tech tree.
- If your mod adds lots of content, it's a good idea to move this code into a new file and call functions from `Awake()`

At this point, the new `Unlock` will exist in the game, but it won't look good, so next we'll update some fields once some in-game data has loaded.

## Updating Fields Using In-Game Data

If we want to re-use existing sprites or align our `Unlock` to existing ones on the Tech Tree, we need to do that after that data has loaded. [Equinox's Mod Utils](https://thunderstore.io/c/techtonica/p/Equinox/EquinoxsModUtils/) provides a handy event for doing this. First, let's create the event and bind it so we don't forget to.

```csharp
void Awake(){
    EMUAdditions.AddNewUnlock(new NewUnlockDetails(){...});
    EMU.Events.GameDefinesLoaded += OnGameDefinesLoaded;
}

private void OnGameDefinesLoaded(){

}
```

### Aligning The Unlock With Existing Ones

I'll be placing my new unlock in the empty slot to the left of Excavator Bit MKI:

![Empty Slot](https://i.imgur.com/dAz07iY.png)

To do that, I'll set its `requiredTier` to the same as Excavator Bit MKI and its `treePosition` to the same as `Basic Powder Bricks`:

```csharp
private void OnGameDefinesLoaded(){
    Unlock myUnlock = EMU.Unlocks.GetUnlockByName(myUnlockName);
    Unlock excavatorBit = EMU.Unlocks.GetUnlockByName(EMU.Names.Unlocks.ExcavatorBitMKI);
    Unlock bricks = EMU.Unlocks.GetUnlockByName(EMU.Names.Unlocks.BasicPowderBricks);

    myUnlock.requiredTier = excavatorBit.requiredTier;
    myUnlock.treePosition = bricks.treePosition;
}
```

Now our new `Unlock` is nicely aligned on the Tech Tree:

![Aligned Unlock](https://i.imgur.com/0KSl0Su.png)

### Copying An Existing Sprite

To copy an existing sprite, the steps are the same for updating the position. We'll keep things clean by moving our existing code to a function and add some code for copying a sprite. You can use the `.sprite` member of an existing `Unlock` or the `.rawSprite` member of an existing `ResourceInfo`. I'll set mine to use Limestone's icon.

```csharp
private void OnGameDefinesLoaded(){
    Unlock myUnlock = EMU.Unlocks.GetUnlockByName(myUnlockName);
    AlignUnlockOnTechTree(myUnlock);

    ResourceInfo limestone = EMU.Resources.GetResourceInfoByName(EMU.Names.Resources.Limestone);
    myUnlock.sprite = limestone.rawSprite;
}
```

![Limestone Sprite](https://i.imgur.com/daER1XC.png)

## Loading A Sprite From File

To use your own image, first create one that's 256x256. Resolution doesn't matter too much, but any bigger than that and scaling might cause some issues, just make sure the image is a square. Next, you need to add it to your project: 

1. (Optional) Create a folder in your project called 'Images' by:
   1. Right clicking the project (not the solution), in my case that's EMUAdditions
   2. Hovering over 'Add'
   3. Clicking 'New Folder'
   ![Adding a new folder](https://i.imgur.com/XewUGui.png)
   4. Name it images
2. Drag your image file into that folder
3. Click the image in the solution explorer to view it's properties
   1. If you can't see the Properties Window, press F4 to view it.
   2. If that doesn't work, go to Menu Bar > View > Properties Window
4. In the Properties Window, change 'Build Action' to 'Embedded Resource'
   ![Embedded resource](https://i.imgur.com/Qs0NKRT.png)

Now that our image has been added to the project, we need to load it and assign it to the `Unlock` as we create it:

**Note:** The path to your image is: {Default Namespace}.{Folder Path}.{Image Name Including Extension}

```csharp
namespace MyModNamespace
{
    public class MyModPlugin : BaseUnityPlugin 
    {
        void Awake(){
            Sprite myUnlockSprite = EMU.Images.LoadSpriteFromFile("MyModNamespace.Images.VoidChests.png");
            EMUAdditions.AddNewUnlock(new NewUnlockDetails(){
                displayName = myUnlockName,
                description = "Description of my new Unlock",
                category = Unlock.TechCategory.Terraforming,
                requiredTier = TechTreeState.ResearchTier.Tier2,
                coreTypeNeeded = ResearchCoreDefinition.CoreType.Purple,
                coreCountNeeded = 20,
                treePosition = 50,
                dependencyNames = new List<string>(){ EMU.Names.Resources.MiningDrill },
                sprite = myUnlockSprite
            });
        }
    }
}
```

![Custom Sprite](https://i.imgur.com/A7A6ZT5.png)

## Checking If Your Unlock Is Active

EMUA can't return the ID of our new `Unlock` from `AddNewUnlock()` as it hasn't been assigned one yet. We'll need to fetch and store the ID once it's been assigned using the `EMU.Events.GameDefinesLoaded` event. If you haven't already created this event as part of this tutorial, check [this section](#updating-fields-using-in-game-data).

```csharp
int myUnlockId;

private void OnGameDefinesLoaded(){
    Unlock myUnlock = EMU.Unlocks.GetUnlockByName(myUnlockName);
    myUnlockId = myUnlock.uniqueId;
}
```

Then we can use this ID later in our patches to change their behaviour:

```csharp
if(TechTreeState.instance.IsUnlockActive(myUnlockId)){
    // do stuff
}
```

I haven't tested this, but if you need to execute code only once when the `Unlock` is activated / deactivated, you could try patching `TechTreeState.UnlockTech()` and `TechTreeState.DeactivateTech()` wth postfixes:

```csharp
[HarmonyPatch(typeof(TechTreeState), nameof(TechTreeState.UnlockTech))]
[HarmonyPostfix]
static void OnTechActivated(int unlockId){
    if(unlockId == myUnlockId){
        Debug.Log($"{myUnlockName} was activated!");
    }
}

[HarmonyPatch(typeof(TechTreeState), nameof(TechTreeState.DeactivateTech))]
[HarmonyPostfix]
static void OnTechDeactivated(int unlockId){
    if(unlockId == myUnlockId){
        Debug.Log($"{myUnlockName} was deactivated!");
    }
}
```