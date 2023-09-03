# Defining new forms

## Part 1 - The Transformation Class
Defining a new form is quite simple. To begin, create a new Class and have it inherit from the `Transformation` class located inside the `DBZGoatLib.Model` namespace:

```csharp
using DBZGoatLib.Model

public class LSSJ4Buff : Transformation
{

}
```

Visual Studio should now inform you that you must implement this abstract class. In Visual Studio 2022, you can right-click the class > Quick actions and Refactoring > Implement Abstract Class. This will add several new methods which contain all information to be filled in:

![image](https://user-images.githubusercontent.com/4214215/211176194-261fcb05-4232-48fc-b17c-63195d63cc46.png)

There should now be a bunch of methods to implement. Let's go through them one by one:

### FormName()
This method returns the full name of the transformation. This is the name of the buff and the text string that pops up when you enter this form.

```csharp
public override string FormName() => "Legendary Super Saiyan 4";
```

### TextColor()
This method returns a Color struct (Under the `Microsoft.Xna.Framework` namespace) which is simply the color of the text which shows up when you transform.

```csharp
public override Color TextColor() => Color.HotPink;
```

### Stackable()
This method returns a Boolean which determines whether this form is stackable or not. Stackable forms can be harder to implement as having it on the transformation menu means the user would have to open the menu each time they want to stack this form with another form. Consider having your mod register a new Keybind dedicated to entering this form if you decide to make your form stackable.

```csharp
public override bool Stackable() => false;
```

### HairTexturePath()
This method returns a string with the path to the hair texture used by this form. Have this return null or an empty string (`string.Empty`) to have this form not change the player's hair texture.

```csharp
public override string HairTexturePath() => "MyMod/Assets/LSSJ4Hair";
```

### SaiyanSparks()
This method returns a boolean that determines whether this form should render electric sparks in front of the player.

```csharp
public override bool SaiyanSparks() => true;
```

### SoundData()
This method returns a SoundData struct which contains the information related to this form's audio. If your form has neither a start-up sound nor an audio loop that plays while in this form, you can return `new SoundData()` with no values to tell GoatLib to not play any sounds when the player enters this form.

If you do plan on having sound, you should know the fields that go into the SoundData struct:

|Name|Type|Description|
|:---|:--|:--|
|StartAudioPath|string|The path to the audio file to be played when you enter a form. Leave it as an empty or null string to not play any sound when you enter the form.|
|LoopAudioPath|string|The path to the looping audio file to be played when you are in a form. Leave it as an empty string or null string to not play any sound when you are in the form.|
|LoopSoundDuration|int|The number of TICKS that this audio file lasts. Remember that Terraria runs at 60 ticks/second. So a 2-second audio loop is 120 ticks.|

```csharp
public override SoundData SoundData() => new SoundData("DBZMODPORT/Sounds/SSJAscension", "DBZMODPORT/Sounds/SSJ3", 260);
```


### AuraData()
This method returns an AuraData struct which contains this form's data in regard to the Saiyan aura effects. If your form does not have an aura around the player (Or if you are using your own aura handling!) return an empty AuraData (`new AuraData()`).

If you do wish to use a Sauyan aura, you should know the fields that go into the AuraData struct:

|Name|Type|Description|
|:--|:--|:--|
|AuraPath|string|The path to the file to be used for the aura. GoatLib comes with a simple aura under `DBZGoatLib/Assets/BaseAura` which can be recolored.|
|Frames|int|The amount of frames of animation the aura contains. The provided aura in GoatLib has 4 frames.|
|BlendState|BlendState|The blend state to use for this sprite. If using the provided aura, use AlphaBlend|
|Color|Color|What color to apply to the aura sprite. If your aura sprite is black and white, you assign it color here. If your aura is already colored, set this to White (255,255,255).|

```csharp
public override AuraData AuraData() => new AuraData("MyMod/Assets/LSSJ4Aura", 4, BlendState.AlphaBlend, new Color(250, 74, 67));
```

### KiBarGradient()
This method returns a [Gradient](https://github.com/yoshisman8/DBZGoatLib/wiki/Creating-Gradients) object which contains the color gradient the Ki Bar changes to when in this form. If you do not wish your form to change the Ki Bar's color, have this method return `null`.

```csharp
public override Gradient KiBarGradient() => new Gradient(new Color(255, 56, 99)).AddStop(1f, new Color(156, 0, 34));
```

### CanTransform()
This is the first important method. Each time the user attempts to enter this form, this method is called. If this method returns True, the user will be able to transform into this form. If this returns false, they won't. Several pro tips for crafting your CanTransform method:
* Check whether the player already has this buff.
* Check for whether the player has unlocked this form (If this form is meant to be unlocked).
* If this form is trait-locked, check if the player has that trait.

```csharp
public override bool CanTransform(Player player)
{
    var modPlayer = player.GetModPlayer<MyModPlayer>();

    // GPlayer is DBZGoatLib's mod class. It contains the player's current trait.
    bool isLegendary = player.GetModPlayer<GPlayer>().Trait == "Legendary"; 

    return !player.HasBuff<LSSJ4Buff>() && modPlayer.LSSJ4Achieved && isLegendary;
}
```

### OnTransform()
This is the second method. Each time the player *successfully* enters this form, this method is run. This method is intended to be used for flipping variables, activating timers, or otherwise performing background logic.

```csharp
public override void OnTransform(Player player) => 
    player.GetModPlayer<MyModPlayer>().LSSJ4Active = true;
```
### PostTransform()
This is the last method. Each time the player exits this form, this method is run. Much like OnTransform(), this method is meant for logic. Such as turning flags off, stopping timers, and other background processes. 

```csharp
public override void OnTransform(Player player) => 
    player.GetModPlayer<MyModPlayer>().LSSJ4Active = false;
```

## Step 2 - SetStaticDefaults
You may have noticed that nothing of what we set is, well, the actual effects of our buff! To set these values, you must override the `SetStaticDefaults()` method. And within this method, set the values for your form's buffs.

```csharp
public override void SetStaticDefaults()
    {
        damageMulti = 3.8f; // The Damage multiplier. 1f is 0% bonus, 1.2f is 20% bonus, 3.2f is 220% and so on.
        speedMulti = 3.50f; // The speed multiplier. 1f is 0% bonus 1.5f is 50% bonus, etc.

        // The rate at which ki is drained. You lose this much ki every TICK. 
        // Terraria runs at 60 ticks per second. So you lose 60 times this value every second.
        // 4.5f = 270 ki/sec for example
        kiDrainRate = 4.5f; 
        kiDrainRateWithMastery = 2.5f;

        attackDrainMulti = 1.70f; // Extra Ki usage multiplier, higher value means you use more Ki on ki attacks
        baseDefenceBonus = 41; // Bonus to defense

        base.SetStaticDefaults(); // ALWAYS call this somewhere in your SetStaticDefaults()!
    }
```

And that's that for your buff! You do not have to implement your own Update() or ModifyBuffTip() code, the API handles those automatically! If you *do* want some custom Update() logic- Perhaps to render a special visual effect or to process some other custom effect- just make sure to run `base.Update()` in your override or the buff won't apply the buff effects!

## Step 3A - [Adding your form to the Transformation Menu](https://github.com/yoshisman8/DBZGoatLib/wiki/Creating-Custom-Transformation-Menus)

## Step 3B - Entering a Transformation Manually
Sometimes, a transformation isn't meant to be accessible through the transformation menu. Perhaps this form has its own Keybind, or you access it automatically when a criterion is met. Regardless of when this condition is met, to start a transformation all you must do is call the following method:

```csharp
TransformationHandler.Transform(Player, TransformationInfo)
```

This method simply takes in 2 parameters: a `Player` instance for the player being transformed and a `TransformationInfo` struct with the transformation in question. You are free to perform as complex or as simple logic as needed. Just remember that you must also tell GoatLib when to end transformations using `TransformationHandler.ClearTransformations(Player)` or `TransformationHandler.EndTranformation(Player, TransformationInfo)`. 

Here is an example of a `ProcessTriggers()` override which you could feasibly do inside of a `ModPlayer` class in your own mod:


```csharp
public override void ProcessTriggers(TriggersSet triggersSet)
{
    if (MyPlayerClass.MySpecialHotkey.JustPressed)
    {
        if (!TransformationHandler.IsTransformed(Player)) {
            TransformationHandler.Transform(Player, LSSJ4.LSSJ4Info);
        else
            TransformationHandler.EndTransformation(Player, LSSJ4.LSSJ4Info);
    }
}
```

This simple code will attempt to transform the user into our example LSSJ4 form when a special hotkey is pressed, however it will only actually execute the transformation if that form's criteria are met as defined by our CanTransform() delegate we made earlier.

## Step 4 - Localization
As of v1.4.4 of tModLoader, hard-coded strings are bad and should be avoided. Instead, you must set up a localization file which will contain the name of your transformation. This should be placed inside your `Localization` folder in your Mod's main directory. Refer to [tModLoader's Localization Guide](https://github.com/tModLoader/tModLoader/wiki/Localization) for more help.

```hjson
Mods: {
	YourMod: {
		Buffs: {
			MyFormBuff: {
				DisplayName: Super Saiyan Example
				Tooltip: This line is overwritten in code, but must be defined anyways.
			}
		}
	}
}
```