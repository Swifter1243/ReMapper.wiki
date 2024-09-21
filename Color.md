All colors in the beatmap are read as an RGB array.

`[r, g, b]`

But before the map is saved, ReMapper provides some useful ways to generate RGB colors by utilizing different formats.

# HEX

Hexidecimal numbers use a "base 16" format, meaning that we "carry the 1" at 16 instead of 10. You are probably used to seeing it in other programs, it looks something like:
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
rm.HEXtoRGB([0.66, 0.98, 0.89]) // ~ #A9FBE3
```