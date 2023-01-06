## Step 0 - What is a trait?
Traits are entirely passive properties of a character that are determined when the character is created. At its simplest form, a trait can simply be a boolean which enables things on a character to occur. 

## Step 1 - The TraitInfo Struct
This struct contains all of the information relating to a trait. These are its components:

|Name|Type|Description|
|:---|:---|:---|
|Name|String|The name of this trait. Try to make it unique as it could otherwise be confused with other traits!|
|Chance|double|The chance of this trait to happen. No trait can occur 100% of the time, but the closer this value is to `1` the more likely it is to be obtained. Values like `0.25` would roughly represent a 25% chance.|
|Color|Gradient|The color this trait changes the Ki Bar to. Set this to Null if you do not want this trait to change the Ki bar's color. See [Creating Gradients](https://github.com/yoshisman8/DBZGoatLib/wiki/Creating-Gradients) for more information in creating and defining gradients. |
|IfTrait|Action<Player, TraitInfo>|A delegate that is run when once when the user gains this trait and then again each time the user loads into a world.|
|IfUntrait|Action<Player, TraitInfo>|A delegate that is run once when the user loses this trait.|

## Step 2 - Registering Traits
Registering traits is done through the `TraitHandler` using the `TraitHandler.RegisterTrait()` method.

```csharp
TraitHandler.RegisterTrait(MyTrait);
```

**Remeber to unregister your trait when unloading your mod!**
```csharp
TraitHandler.UnregisterTrait(MyTrait);
```
