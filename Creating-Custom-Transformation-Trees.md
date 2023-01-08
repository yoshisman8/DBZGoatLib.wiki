## Step 0 - Visualizing
GoatLib's Transformation UI is composed of an invisible 8 x 5 grid that can hold within it any number of "Nodes" and "Connectors". Aspiring modders can create transformation trees by defining any number of these Nodes and Connectors and registering the resulting panel to the library. 

![BackGridNoline](https://user-images.githubusercontent.com/4214215/210900413-e6f5a017-1f35-4c43-90ff-f6a275caafcc.png)
> Nodes made visible for example purposes, these red squares do not show up in the actual game.

There are chiefly 2 kinds of transformation trees:
#### Complete Trees
These are panels that define their `Complete` boolean as `true`. These panels have to be swapped into by clicking the `<` and `>` buttons on the top of the Transformation Menu. There is no real limit as to how many transformation menus the game can have nor how many panels any one mod can register. **However be noted that the base game transformation menu will always be displayed first upon entering a world!**

#### Partial Trees
These are panels that define their `Complete` boolean as `false`. Unlike complete panels, these panels are *appended* to the base game's transformation menu. For example, if you were adding a singular new form that is accessed at a post-Moon Lord state, you could define a single node and any series of connectors leading to that node and have this form be added to the main game's panel rather than sit alone as its own panel.

### The Grid
As stated before, transformation menus contain an imaginary 8 x 5 grid. When placing things into this grid, it's useful to think in terms of coordinates. With (0, 0) being the top-left-most spot on the grid. Note that grid coordinates need not be absolute! You *can* have half-steps or even quarter steps! A coordinate of (2, 2.5) is just as valid! 

## Step 1 - Tne TransformationTree class
Defining a new transformation tree is quite simple. To begin, create a new class and have it inherit from the `TransformationTree` class located inside the `DBZGoatLib.Model` namespace:

Visual Studio should now inform you that you must implement this abstract class. In Visual Studio 2022, you can right-click the class > Quick actions and Refactoring > Implement Abstract Class. This will add several new methods which contain all information to be filled in:

![image](https://user-images.githubusercontent.com/4214215/211177682-27bf26c5-da51-453d-83c3-ec5b7c58c088.png)

There should now be a bunch of methods to implement. Let's go through them one by one:

### Name()
This method returns the string name of the tree. Even if your tree is a partial tree, you should be sure to define a unique name to avoid issues with other mods!.

```csharp
public override string Name() => "LSSJ Partial Tree";
```

### Complete()
This method returns a boolean that tells GoatLib whether this is a complete tree (True) or a partial ree (False). 

```csharp
public override bool Complete() => false;
```

### Condition()
This method returns a boolean that tells GoatLib whether the player can view this tree or not. Returning true unless your tree has a special condition for being viewed.

```csharp
public override bool Condition(Player player) => true;
```

### Nodes()
This method returns an array of `Node` structs. Each one of these structs represents a clickable buff button which is displayed on the grid. These are the properties of a Node struct:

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

```csharp
// Our condition for whether our Node is unlocked
public bool UnlockCondition(Player player)
{
    return player.GetModPlayer<MyModPlayer>().LSSJ4Achieved && player.GetModPlayer<GPlayer>().Trait == "Legendary";
}

// our condition for whether or not our Node is discoevered
public bool DiscoverCondition(Player player)
{
    var ModPlayer = player.GetModPlayer<MyModPlayer>();
    
    // For this example, we are assuming that you know how to fetch data from Dragon Ball Terraria
    // to fetch whether their form is unlocked or not.
    return ModPlayer.lssj3Achieved && player.GetModPlayer<GPlayer>().Trait == "Legendary";
}

public override Node[] Nodes() => new Node[]
{
    new Node(4, 3, "LSSJ4Buff", "DBTBalance/Buffs/LSSJ4Buff", "Only defeating a foe of cosmic proportions can unlock this power.", UnlockCondition, DiscoverCondition)
};
```

### Connections()
This method returns an array of `Connector` structs. Each connector represents a vertical or horizontal line which is placed on the grid and rendered below nodes. These are the properties of a Connector struct:

|Name|Type|Description|
|:---|:---|:---|
|StartPosX|float|The X coordinate within the Transformation Menu's grid. Min value 0f max value 8f. Decimals are allowed!|
|StartPosY|float|The Y coordinate within the Transformation Menu's grid. Min value 0f max value 5f. Decimals are allowed!|
|Length|float|How many nodes in length this connector is. Decimal values are allowed!|
|Vertical|boolean|Whether this is a Vertical (true) or Horizontal (false) connector. **NOTE:  Connectors are ALWAYS drawn left-to-right if horizontal and up-to-down if vertical.**|
|Color|Gradient|The color gradient of this connector. See [Creating Gradients](https://github.com/yoshisman8/DBZGoatLib/wiki/Creating-Gradients) for more info on defining and creating Gradients.|

```csharp
public override Connection[] Connections() => new Connection[]
{
    new Connection(3,3,1,false,new Gradient(Color.LightGreen).AddStop(0.60f, new Color(255, 56, 99)))
};
```
---
And that's it! DBZGoatLib automatically detects and load/unloads your panels, no further hassle required!