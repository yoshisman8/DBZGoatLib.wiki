# Defining new forms

## Part 1 - The buff itself
To define a new saiyan form, you first start by creating your saiyan buff. This buff must inherit the `Transformation` class defined in the API.

```csharp

public class LSSJ4Buff : Transformation
{

}
```

Next, you'll want to set its static values, this includes the buff name and the stat changes. 
***NOTE***: Always call `base.SetStaticDefaults()` either before or after setting all your values!

```csharp

public class LSSJ4Buff : Transformation
{
    public override void SetStaticDefaults()
        {
            DisplayName.SetDefault("Legendary Super Saiyan 4"); // The buff's name on the tooltip

            damageMulti = 3.8f; // The Damage multiplier. 1f is 0% bonus, 1.2f is 20% bonus, 3.2f is 220% and so on.
            speedMulti = 3.50f; // The speed multiplier. 1f is 0% bonus 1.5f is 50% bonus, etc.

            // The rate at which ki is drained. You lose this much ki every TICK. 
            // Terraria runs at 60 ticks per second. So you lose 60 times this value every second.
            // 4.5f = 270 ki/sec for example
            kiDrainRate = 4.5f; 
            kiDrainRateWithMastery = 2.5f;

            attackDrainMulti = 1.70f; // Extra Ki usage multiplier, higher value means you use more Ki on ki attacks
            baseDefenceBonus = 41; // Bonus to defense

            Stackable = false; // This form cannot be stacked with other forms.

            base.SetStaticDefaults(); // ALWAYS call this somewhere in your SetStaticDefaults()!
        }
}
```

And that's that for your buff! You do not have to implement your own Update() or ModifyBuffTip() code, the API handles those automatically! If you *do* want some custom Update() logic- Perhaps to render a special visual effect or to process some other custom effect- just make sure to run `base.Update()` in your override or the buff wont apply the buff effects!

## Part 2 - The Transformation Info
So we have the buff itself sorted out, that's half the battle, right? Well not quite. We need to turn this run-of-the-mill buff into a bonafide transformation now! To do this, we need to define and store a TransformationInfo object! Let's learn about those real quick:

### TransformationInfo
TransformationInfo is a Struct, a read-only piece of data which simply stores all of the data related to your transformation for the API to handle. Each transformation you add requires its own TransformationInfo. Let's see what are all of the parts of a TransformationInfo:

|Name|Type|Description|
|:--|:--|:--|
|buffID|int|The Type of your buff, you can easily obtain this by using `ModContent.BuffType<YourBuffClass>()`.|
|buffKeyName|string|The CASE SENSITIVE name of your buff's class.|
|stackable|bool|Whether this form can be stacked or not.|
|transformationText|string|The text that floats up from the player when you enter this form.|
|tranformtionColor|Color|The color to be used with the transformationText.|
|condition|Predicate<Player>|The first delegate, it's a method or function which is checked each time you tell the API to transform into a form, it will run this code which returns True or False depending on whether the player can enter that form that time.|
|onTransform|Action<Player>|The second delegate, it's a method or function which is run after the player successfully enters this form. Useful for flipping variables on, starting timers, playing special sounds, and anything really.|
|postTransform|Action<Player>|The last delegate, it's a method or function which is run after the user exits this form. Useful for turning variables off, ending timers, playing special messages or sound effects, and any other myriad uses.|
|animationData|AnimationData|This is another Struct that holds all of the data related to this transformation's animations. Let's take a look at that now.|
|KiBarGradient|Gradient|The color which the Ki Bar changes to when this form is active. Set to Null to keep the bar the same. See [Creating Gradients](https://github.com/yoshisman8/DBZGoatLib/wiki/Creating-Gradients) for more info on defining and creating Gradients.|


### AnimationData
This struct holds within it 2 more structs and one boolean. Let's see what each one does:

|Name|Type|Description|
|:--|:--|:--|
|Aura|AuraData|This contains another struct, AuraData, which holds the information relating to the aura to be displayed for your form. If your form has no aura or if you want to handle your aura externally, setting this to a new, empty struct through `new AuraData()` will cause no aura to be rendered by GoatLib.|
|HairPath|string|The path to the file to be used as the Hair texture. Leave as an empty or null string to not change the user's hair.|
|Sparks|Bool|Whether to render electric sparks around the player when this aura is active.|
|Sound|SoundData|This contains the last struct, SoundData, which contains all info relating to the sounds to be played for this transformation. Including the sound when you enter the transformation and the looping sound while it is active.|

### AuraData
This struct contains the data for the aura seen around the player when transformed. Note that this is not mandatory! You can have a transformation with no aura by simply setting this to an empty/blank struct when defining your AnimationData.

|Name|Type|Description|
|:--|:--|:--|
|AuraPath|string|The path to the file to be used for the aura. GoatLib comes with a simple aura under `DBZGoatLib/Assets/BaseAura` which can be recolored.|
|Frames|int|The amount of frames of animation the aura contains. The provided aura in GoatLib has 4 frames.|
|BlendState|BlendState|The blend state to use for this sprite. If using the provided aura, use AlphaBlend|
|Color|Color|What color to apply to the aura sprite. If your aura sprite is black and white, you assign it color here. If your aura is already colored, set this to White (255,255,255).|

### SoundData
This struct contains the information on this transformation's audio. You can have silent transformations by simply setting this to an empty/blank struct when defining your AnimationData.

|Name|Type|Description|
|:---|:--|:--|
|StartAudioPath|string|The path to the audio file to be played when you enter a form. Leave it as an empty or null string to not play any sound when you enter the form.|
|LoopAudioPath|string|The path to the looping audio file to be played when you are in a form. Leave it as an empty string or null string to not play any sound when you are in the form.|
|LoopSoundDuration|int|The number of TICKS that this audio file lasts. Remember that Terraria runs at 60 ticks/second. So a 2-second audio loop is 120 ticks.|

---

Once you have filled in all the data required, let's start defining our Transformation Info. For this example, we'll assume that we want to do the following:

1 - To enter LSSJ4, you must be in LSSJ3 and have unlocked LSSJ4.
2 - Once in LSSJ4, we turn on a flag inside our own player class to be used in other parts of our mod.
3 - when we exit LSSJ4, we turn off this flag.

So that's our 3 delegates. To make things easier, let's set them as Static method within our LSSJ4Buff class:

```csharp

// This will be our first delegate, it will be called by the API when we try to enter LSSJ4, if this returns true, the transformation occurs Otherwise, nothing happens.
public static bool CanTransform(Player player)
{
    MyPlayer myPlayer = player.GetModPlayer<MyPlayer>();

    if (myPlayer.UnlockedLSSJ4 == false)
      return false;

    // We are handwaving the process of checking for LSSJ3 as this is not the scope of this guide. 
    // For the sake of this example, we assume you know how to read into DBT's assembly to find this information yourself.
    if (myPlayer.IsLSSJ3 == false)
      return false; 

    return true;
}

// This is the 2nd delgate. It will be called right after the user transforms. For this example let's say we want to use this chance to turn some flags on the player for miscellaneous effects.
public static void OnTransform(Player player)
{
    MyPlayer myPlayer = player.GetModPlayer<MyPlayer>();
    myPlayer.IsLSSJ4 = true;
}

// And our last delegate. It will be called right after the user exits this form. 
// We can use this to turn off the flags we enabled in OnTransform().
public static void PostTransform(Player player)
{
    MyPlayer myPlayer = player.GetModPlayer<MyPlayer>();
    myPlayer.IsLSSJ4 = false;
}
```

Now that we have all of our data, let's put it all together. For this example, we are assuming we have our own Hair and Aura files to use. And for the sake of convenience, we will make this TransformationInfo a static property of our LSSJ4Buff class. 

```csharp
public static TransformationInfo LSSJ4Info =>
  new TransformationInfo(
    ModContent.BuffType<LSSJ4Buff>(), // Our buff Type
    "LSSJ4Buff", // The name of the class with the buff
    false, // This form is non-stackable
    "Legendary Super Saiyan 4", // Our transformation text
    Color.HotPink, // Gotta make it hot pink, we just gotta
    CanTransform, OnTransform, PostTransform, // Our 3 delegates we created earlier.
    new AnimationData( // We begin our new AnimationData object
      new AuraData(
        "MyMod/Assets/LSSJ4Aura", // The path to the aura file, let's assume it's black and white.
        4, // The aura has 4 frames of animation.
        Blendstate.AlphaBlend, // Alphablend works well for how we are rendering this sprite. If unsure you can default to this one.
        new Color(250, 74, 67)), // The color of our aura, let's go for a vibrant red!
      true, // We do want the cool electric sparks around our player
      new SoundData( 
        "DBZMODPORT/Sounds/SSJAscension", // let's use DBT's transformation sound
        "DBZMODPORT/Sounds/SSJ3", // As well as its SSJ3 sound loop.
         260), // We know that sound loop lasts for about 260 ticks or 4.3 seconds.
      "MyMod/Assets/LSSJ4Hair") // Lastly we pass the sick new hair we want our form to give us.
```

## Step 3 - Registering Forms
Now that our form has been defined, we need to be sure to Register it! This is done rather simply through the TransformationHandler static class. Best practice is to Register your transformation in your Load() method in your Mod. 

**NOTE** Always make sure to unregister your transformation on your Unload() method as well! Otherwise strange things could happen!

```csharp
public class MyMod : Mod
{

  public override void Load()
  {
    TransformationHandler.RegisterTransformation(LSSJ4Buff.LSSJ4BuffInfo);
  }
  
  public override void Unload()
  {
    TransformationHandler.UnregisterTransformation(LSSJ4Buff.LSSJ4Info);
  }
}
```

## Step 4A - [Adding your form to the Transformation Menu](https://github.com/yoshisman8/DBZGoatLib/wiki/Defining-Custom-Transformation-Menus)

## Step 4B - Entering a Transformation Mually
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