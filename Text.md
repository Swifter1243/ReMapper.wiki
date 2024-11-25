# Setup

A `Text` class handles creating objects from strings of text.

The constructor takes in a path to a [text model](#text-model) which will act as the "font" for the text.
```ts
const text = await rm.text('my_model')
```

## Alignment

Before the text is placed, there are certain "anchor" options which determine where the text grows from. You can imagine these as similar to the alignment options in pretty much all text editors.

![S168I36U7EHc2Q10l0lyaw](https://github.com/user-attachments/assets/49a03932-2e10-4851-b6d4-cb6a7a5f3587)

* `horizontalAnchor` - Determines where the text is anchored horizontally (can be "Left", "Center", and "Right").
* `verticalAnchor` - Determines where the text is anchored vertically (can be "Top", "Center" and "Bottom").

```ts
text.horizontalAnchor = 'Center'
text.verticalAnchor = 'Bottom'
```

## Positioning

A few options are available to transform the text. You can imagine it as effecting all of the text uniformly, similarly to a parent track.

* `position` - Changes the center position of the text.
* `rotation` - Rotates text around it's center.
* `scale` - Scales the text from it's center.

```ts
text.position = [0, 0, 10]
text.rotation = [30, 0, 0]
text.scale = [0.5, 0.5, 0.5]
```

## Spacing

There also some options to change the spacing of the text. Letters are considered mono-spaced, meaning that each character is the same width.

* `letterSpacing` - determines the distance between individual letters.
* `wordSpacing` - determines the width of spaces, which is the only exception to the mono-spaced format.

```ts
text.letterSpacing = 0.8
text.wordSpacing = 0.8
```

# Placing Text As Objects

Make sure all alignment, positioning, and spacing settings are set before creating objects out of the text.

## To Objects

You can use the `toObjects` function on it to create an array of read only [model objects](Model-Objects#model-objects) based on an input string.
```ts
const helloWorldText = text.toObjects('Hello World!')
```

You can use these objects in whatever way you please, such as plugging them in as the [model input](Model-Scene#model-input) for a model scene.
```ts
const text = await rm.text('my_model')
const helloWorldText = text.toObjects('Hello World!')

// TODO: update this!!
const scene = rm.modelScene.static(helloWorldText)
scene.instantiate()
```

## To Walls

You can also use the `toWalls` function on `Text` to automatically plug the result of `toObjects` into [model to wall](Walls#model-to-wall).
```ts
const text = await rm.text('my_model')
text.toWalls(map, 'Hello World!', 0, 20)
```
It uses the same parameters as `modelToWall` except the input model is replaced with the text you want to turn into walls.

# Text Model

A text model basically composes of models for every single character you might want to use.

![image](https://github.com/user-attachments/assets/95c095da-652a-426e-bb2a-f4f1352b84b0)

For all of the objects composing a character, they should all share a material with a name which matches the character you want to use.
* Tip: If you have a selection of the objects composing your character and want them all to have a shared material, create a material on the active element, and then `Ctrl + L` -> `Link Materials`

![image](https://github.com/user-attachments/assets/780a2a44-8647-4ba3-b3f3-04f3ee5716ac)

You should then use [ReMapper Blender Exporter](https://github.com/Swifter1243/ReMapper-Blender-Exporter) to turn this into a `.rmmodel` file. 

[Here](https://drive.google.com/drive/folders/1AQjNkXDj0W81lSEFAJZAZsmcdlB4yBlI?usp=drive_link) is a download to an example of a working model.