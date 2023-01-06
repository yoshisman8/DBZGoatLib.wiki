## Step 0 - Visualizing
GoatLib's Transformation UI is composed of an invisible 8 x 5 grid that can hold within it any number of "Nodes" and "Connectors". Aspiring modders can create transformation trees by defining any number of these Nodes and Connectors and registering the resulting panel to the library. 

![BackGridNoline](https://user-images.githubusercontent.com/4214215/210900413-e6f5a017-1f35-4c43-90ff-f6a275caafcc.png)
> Nodes made visible for example purposes, these red squares do not show up in the actual game.

There are chiefly 2 kinds of transformation panels:
#### Complete Panels
These are panels that define their `Complete` boolean as `true`. These panels have to be swapped into by clicking the `<` and `>` buttons on the top of the Transformation Menu. There is no real limit as to how many transformation menus the game can have nor how many panels any one mod can register. **However be noted that the base game transformation menu will always be displayed first upon entering a world!**

#### Partial Panels
These are panels that define their `Complete` boolean as `false`. Unlike complete panels, these panels are *appended* to the base game's transformation menu. For example, if you were adding a singular new form that is accessed at a post-Moon Lord state, you could define a single node and any series of connectors leading to that node and have this form be added to the main game's panel rather than sit alone as its own panel.

### The Grid
As stated before, transformation menus contain an imaginary 8 x 5 grid. When placing things into this grid, it's useful to think in terms of coordinates. With (0, 0) being the top-left-most spot on the grid. Note that grid coordinates need not be absolute! You *can* have half-steps or even quarter steps! A coordinate of (2, 2.5) is just as valid! 

## Step 1 - The Transformation Panel Info
This struct is the heart and soul of your panel. It contains within it just a small amount of information that defines the entirety of your panel.

### TransformationPanel
|Name|Type|Description|
|:---|:---|:---|
|Name|string|The name of your connector. It is displayed at the middle center of the transformation menu.|
|Complete|boolean|Whether this panel is a completely new panel (true) or whether it is a partial panel to be appended to the base game's panel (false)|
|Connections|Connnection[]|An array of all connections this panel has.|
|Nodes|Node[]||An array of all nodes this panel has.|

Those last two arrays are the meat and potatoes of your panel. Nodes are tied to a single Transformation at a time and act as a way to select a transformation. Connectors, meanwhile, are drawn below Nodes and represent the pretty lines connecting them for ease of reading.

### Node
As stated before, nodes are tied to a single transformation. You cannot define a node without a transformation, but you can have transformations without nodes!

|Name|Type|Description|
|:---|:---|:---|
|PosX|float|The X coordinate within the Transformation Menu's grid. Min value 0f max value 8f. Decimals are allowed!|
|PosY|float|The Y coordinate within the Transformation Menu's grid. Min value 0f max value 5f. Decimals are allowed!|
|BuffKeyName|string|The name of your transformation's class. This should match the `buffKeyName` field on that transformation's TransformationInfo object you registered!|
|IconPath|string|The path to the sprite to be used for the node. While not strictly necessary, it is best to use 32x32 pixel icons to avoid resizing or alignment errors!|
|UnlockHint|string|The hint to be displayed when you click on this node while not having it discovered or unlocked. Think of it as the hint which tells the player where to go or what to fight to unlock this.|
|UnlockCondition|Predicate<Player>|A delegate which is run each frame the menu is drawn. If this method returns false, the node will be drawn with a lock icon over it. If it returns true, this lock will be gone and the node (and thus the transformation itself) can be selected.|
|DiscoverCondition|Predicate<Player>|Another delegate that is ran each frame. If this method returns false, the node will be drawn as a black square rather than using the sprite provided in IconPath. Note that both this and UnlockCondition must return true before the user can select this node!|
|OnSelect|Action<Player>?|(Optional) A delegate that is run when the user successfully selects this node. Useful if you require additional logic to be run when the user selects this node. Can be set to Null.|
|viewOnly|boolean|(Defaults to False) Whether this node is actually selectable. If set to true, clicking the node will not actually select the corresponding form (It will still execute OnSelect if this value is not null). This is useful for forms that are accessed through alternate means (Such as a dedicated hotkey, when using an item, while wearing a specific item, the sky's the limit!). Note that a view-only node will still cause the Mastery bar to be updated if the user is hovering over the node.|

### Connector
Connectors are the decorative glue that holds nodes together. Although not mandatory (you can have panels with empty connector arrays!) connectors add a nice visual feel to the grid.

|Name|Type|Description|
|:---|:---|:---|
|StartPosX|float|The X coordinate within the Transformation Menu's grid. Min value 0f max value 8f. Decimals are allowed!|
|StartPosY|float|The Y coordinate within the Transformation Menu's grid. Min value 0f max value 5f. Decimals are allowed!|
|Length|float|How many nodes in length this connector is. Decimal values are allowed!|
|Vertical|boolean|Whether this is a Vertical (true) or Horizontal (false) connector. **NOTE:  Connectors are ALWAYS drawn left-to-right if horizontal and up-to-down if vertical.**|
|Color|Gradient|The color gradient of this connector. See [Creating Gradients](https://github.com/yoshisman8/DBZGoatLib/wiki/Creating-Gradients) for more info on defining and creating Gradients.|

## Step 3 - Assembling your panel
For this example, we are assuming that we are trying to create a simple partial panel that adds the transformation created in [Creating New Forms](https://github.com/yoshisman8/DBZGoatLib/wiki/Creating-New-Forms). We know that LSSJ1, LSSJ2 and LSSJ3 are located in (1,3), (2,3) and (3,3) respectively. So naturally, we will place this node in (4,3) so it is located to the right of LSSJ3.

We also want to create a connector that stretches from LSSJ3's node (3,3) to LSSJ4's node (Length = 1) and transitions from Light Green to Red. We want this transformation to stop being hidden (Black square icon) after the user has unlocked LSSJ3. And it should only be clickable after the `LSSJ4Achieved` boolean is set to true. 

for this example we are defining everything as Static properties for ease of use. But you can define these delegates, Nodes, Connectors and Panels anywhere you want!

```csharp
public static bool IsLSSJ4Unlocked(Player player)
{
  MyPlayer myPlayer = player.GetModPlayer<MyPlayer>();
  
  return myPlayer.LSSJ4Achieved;
}

public static bool IsLSSJ4Discovered(Player player)
{
  MyPlayer myPlayer = player.GetModPlayer<MyPlayer>();
  
  // We are handwaving the process of checking for LSSJ3 as this is not the scope of this guide. 
  // For the sake of this example, we assume you know how to read into DBT's assembly to find this information yourself.
  return myPlayer.LSSJ3Unlocked;
}

public static TransformationPanel LSSJ4Panel = new("LSSJ4 Panel", // All panels must have a defined name!
    false, // This is not a complete panel, so we set this to false.
    new Node[] { 
      new Node(4, 3, // We place our node in (4,3)
        "LSSJ4Buff", // The BuffKeyName of our transformation. This should match it's TransformationInfo field!
        "MyMod/Assets/LSSJ4Buff", //The path to the sprite for this icon! Be sure it's 32x32 pixels to avoid any sizing or alignment issues!
        "Only defeating an enemy of cosmic proportions can unlock this power.", // The hint we want to tell the player on how to unlock this form!
        IsLSSJ4Unlocked, // Our delegate that checks if we have unlocked this form.
        IsLSSJ4Discovered // Our other delegate that checks if we have discovered this form.
    },
    new Connector[] {
      new Connector(3, 3 // We start this node at (3,3) the position of LSSJ3
        false, // This is a not a vertical connector, so we set this to false
        new Gradient(Color.LightGreen) // We start our new gradient with the color Light Green!
          .AddStop(1f, Color.Red) // We add the color red at the 100% mark of the gradient, creating a Light Green to Red gradient!
    }
);
```

## Step 4 - Registering our Panel
The last step is to simply register your panel through the `UIHandler` class. You can do this easily through the `UIHandler.RegisterPanel()` method.

```csharp
UIHandler.RegisterPanel(LSSJ4Panel);
```

**Remember to unregister your panel when unloading your mod!**
```csharp
UIHandler.UnregisterPanel(LSSJ4Panel)
```