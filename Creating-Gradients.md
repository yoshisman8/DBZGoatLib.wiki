# Credits
### The code for Gradients was graciously provided by KosmicShovel. Check out his work over at [1330 Studios](https://discord.gg/1330studios).
---

A handful of structs through GoatLib will allow what's called a Gradient object when defining things that can contain gradients of color (Such as the Ki Bar and Connector structs for Transformation Panels). Gradients work by defining a starting color and then adding one or more 'stops' with different colors. The library then creates a gradient between those two points. 

Each point (or Stop) has a value from `0f` to `1f` with any decimal value between them being valid. So 0.5f would be 50% or halfway through the gradient. Gradients can have as many stops as you want! As long as you do not have two stops on the same spot the gradient will be valid! 

For example, let's say we wanted to make a Saiyan form change the Ki Bar's color from its default color to a gradient that goes from Red at the start and then transitions all the way to a specific shade of Blue at the very end. 

```csharp
// We create our Gradient with our starting color: Red. This is using the pre-defined Red color from Terraria itself. 
// But we can also define a new color as new Color(R, G, B) where each letter represents the Red, Green, and Blue values!
Gradient gradient = new(Color.Red);

// We then add a 'stop' to our gradient. with a value of Blue as defined by Terraria.
gradient.AddStop(1f, Color.Blue);
```

We can then put this Gradient anywhere we want. If you wish to create a gradient in a more in-line fashion you can also use `.AddStop()` directly after defining your Gradient and chain stops until you have your desired gradient! 

For example, let's say we are defining a new connector for a transformation grid. And we want to have a line that transitions from Blue to Red, to Green, to Yellow, to Purple at equidistance. Here's how you could make such definitions in one fell swoop!

```csharp

// Our connector starts at coordinates (1,2) and extends 4 units horizontally
new Connector(1, 2, 4,
  new Gradient(Color.Blue) // We first define our new Gradient to start as Blue
    .AddStop(0.25f, Color.Red) // Then it transitions to Red, reaching peak red at the 25% mark
    .AddStop(0.50f, Color.Green) // Then the same to Green towards the 50% mark
    .AddStop(0.75f, Color.Yellow) // Then to Yellow at the 75% mark
    .AddStop(1f, Color.Purple) // And lastly to Purple at the 100% mark
  );
```

And remember, you can always define colors using `new Color(R, G, B)` if you wish to use a more specific color!

