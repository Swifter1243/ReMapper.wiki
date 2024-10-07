All colors in the beatmap are read as an RGB (red, green, blue) array, where each channel's influence is encoded between 0-1.

`[r, g, b]`

* Note: RGB values can actually exceed 1, which in terms of lights, causes them to be brighter.

Before the map is saved, ReMapper provides some useful ways to generate RGB colors by utilizing different formats.

# Hexidecimal

Hexidecimal numbers store RGB values in a "base 16" format, meaning that we "carry the 1" at 16 instead of 10. You are probably used to seeing it in other programs, it looks something like:
```
#A9FBE3
```

Using the `rm.HEXtoRGB` function, you can input a string like above and get out the RGB equivalent:
```ts
rm.HEXtoRGB("#A9FBE3") // ~ [0.66, 0.98, 0.89]
```
* Tip: This is particularly useful for using a color picker if you want to hardcode colors into your script.

![image](https://github.com/user-attachments/assets/b73dc087-c5a8-4e6d-9fbb-99ab44ad630a)
```ts
const backLasersColor = rm.HEXtoRGB("#eb4034") // paste in result here
rm.basicEvent.backLasers().on(backLasersColor).push()
```

***

The `rm.RGBtoHEX` function lets you do the reverse, and input an RGB array to get out a HEX string:
```ts
rm.HEXtoRGB(0.66, 0.98, 0.89) // ~ #A9FBE3
```

# HSV (Hue, Saturation, Value)

While RGB reads "red", "green", and "blue" channels, HSV reads as quantities of "hue", "saturation", and "value":
- Hue: The pure color being displayed, it would be like going around a color wheel. Different hues could be "green", "blue", "red", "yellow".. etc.
- Saturation: The vibrance of the color. Zero saturation is completely grayscale, while full saturation is super punchy, pure and bright colors.
- Value: The amount of the color, think of it like a multiplier for the brightness of the color. Zero value is black, while full value is the untouched color made by the other two parameters.

![image](https://github.com/user-attachments/assets/e2081e16-da5e-4420-b346-09a0b6c4e3f8)

This format is an extremely intuitive way to quantify color, which is why you see it in so many color pickers. 

***

RGB colors can be generated from HSV values using the `rm.HSVtoRGB` function:
```ts
rm.HSVtoRGB(0, 1, 1) // ~ [1, 0, 0]
```

Similarly, HSV colors can be generated from RGB values using the `rm.RGBtoHSV` function:
```ts
rm.RGBtoHSV(1, 0, 0) // ~ [0, 1, 1]
```

# Blending Between Colors

If you want to interpolate (blend) colors in the most simple way possible, you can just interpolate all of their values individually. This can be done using the `rm.lerpRGB` function.
```ts
rm.lerpRGB([1, 0, 0], [0, 1, 1], 0.5) // ~ [0.5, 0.5, 0.5]
```

You can visualize this as essentially drawing a straight line through the color wheel.

![image](https://github.com/user-attachments/assets/b5f1bda0-61fb-44f5-b389-bae5470b2aef)
