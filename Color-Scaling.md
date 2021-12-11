# Color-Scaling

Color scaling allows to change the color scheme of an image by doing a linear interpolation (also called Lerp operation) for every pixel according to its intensity

This static method is defined in the static class `GdiPlusExtensions.ColorScaling`

It defines the static extension method

```cs

	public static Bitmap CustomScale(this Bitmap bitmap, Color x, Color y) {...}
```

This Wiki will showcase dithering for the following input image in public domain:

![Sample Image](./Images/x.jpg)

The method `CustomScale()` will scale/interpolate all pixel between the color `x` and color `y` provided as the arguments.

The following script transforms the image in black and white (i.e grayscale as)

```cs
Bitmap bitmap = ...//Open Image
bitmap.CustomScale(Color.Black, Color.White);
```


Alternativly the `Grayscale` method is also availale to do the same:


```cs
Bitmap bitmap = ...//Open Image
bitmap.Grayscale();
```
To produce the output 

![Grayscaled-image](./Images/ScaledImages/x-(Color-[Black],-Color-[White]).png)

Any other color schemes can be taken as well. For example, using Black and Red can be done with

```cs
Bitmap bitmap = ...//Open Image
bitmap.CustomScale(Color.Black, Color.Red);
```
To produce the output 

![Red-Black-Scaled-image](./Images/ScaledImages/x-(Color-[Black],-Color-[Red]).png)

Similarly, using DarkGreen and GreenYellow would be done with


```cs
Bitmap bitmap = ...//Open Image
bitmap.CustomScale(Color.DarkGreen, Color.GreenYellow);
```
To produce the output 

![Greenscaled-image](./Images/ScaledImages/x-(Color-[DarkGreen],-Color-[GreenYellow]).png)