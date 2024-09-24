# General Usage

A `Text` class handles creating objects from strings of text.

The constructor takes in a path to a [text model](#text-model) which will act as the "font" for the text.
```ts
const text = await rm.text('my_model')
```

## To Objects

You can use the `toObjects` function on it to create an array of read only [model object](Model-Scene#model-objects)s based on an input string.
```ts
const helloWorldText = text.toObjects('Hello World!')
```

You can use these objects in whatever way you please, such as plugging them in as the [model input](Model-Scene#model-input) for a model scene.
```ts
const text = await rm.text('my_model')
const helloWorldText = text.toObjects('Hello World!')

const scene = rm.modelScene.static(helloWorldText)
scene.instantiate()
```

## To Walls

You can also use the `toWalls` function on `Text` to automatically plug the result of `toObjects` into [model to wall](Walls#model-to-wall).
```ts
const text = await rm.text('my_model')
text.toWalls('Hello World!', 0, 20)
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