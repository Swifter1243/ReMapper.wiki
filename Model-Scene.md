# General Usage

A `ModelScene` is used to easily manage mass [environment/geometry](environment-and-geometry) object creation and recycling, as well as position objects that have a [track](https://github.com/Swifter1243/ReMapper/wiki/Tracks-and-Animation). It can work in tandem with the [remapper blender exporter](https://github.com/Swifter1243/ReMapper-Blender-Exporter) to manage object positions in Blender.

## Constructor Functions

Constructor functions for `ModelScene`s are stored under a `modelScene` namespace for organization purposes:

![image](https://github.com/user-attachments/assets/9339d8c1-437e-4db6-9de5-8cffff9a3251)

There are 3 constructor functions:
- `static`
- `multipleAnimated`
- `singleAnimated`

The constructor functions take in different parameters, but in general you are providing the information about the [model](#model-objects) and how it will be displayed. Note that this doesn't CREATE the scene, it only sets up the class.

***

`static` requests only a [model input](#model-input). This model is intended to stay the entire map. If the model is animated, the very start of the animation is used.
```ts
const scene = rm.modelScene.static('my_model')
```

***

`multipleAnimated` requests a `SceneSwitch` array, where each scene switch essentially defines a different model and when it will take place. The `model` property is a [model input](#model-input).
```ts
const scene = rm.modelScene.multipleAnimated([
    {
        model: 'my_model_1',
        beat: 0
    },
    {
        model: 'my_model_2',
        beat: 2
    }
])
```

There are also other properties on a `SceneSwitch` to describe how the animation is controlled, such as `animationDuration`, `animationOffset`, and `loop`.
```ts
// Switch to the scene at beat 1, start the animation at beat 3, and until beat 6, play the animation 3 times.

const scene = rm.modelScene.multipleAnimated([
    {
        model: 'my_model_1',
        beat: 1,
        animationOffset: 2,
        animationDuration: 3,
        loop: 3
    }
])
```

***

`singleAnimated` requests a [model input](#model-input), a time to start the animation, and the duration of the animation.
```ts
const scene = rm.modelScene.singleAnimated('my_model', 2, 5)
```

Internally, this also uses the multi-scene approach, but with one `SceneSwitch`. If you want to access the `SceneSwitch` that is used, you can provide a callback.
```ts
const scene = rm.modelScene.singleAnimated('my_model', 2, 5, (sceneSwitch) => {
    sceneSwitch.loop = 20
})
```

## Model Input

Whenever a constructor function requests a "model input" (whether that be `StaticModelInput` or `AnimatedModelInput`), it's requesting the model and/or information on how to process the model.

The most simple case is just a path to a `.rmmodel` file (with the `.rmmodel` extension being optional), which will asynchronously fetch it on instantiation.
```ts
const scene = rm.modelScene.static('my_model')
```

You can also provide an array of [model objects](#model-objects):
```ts
const scene = rm.modelScene.static([
    {
        position: [0, 0, 0],
        rotation: [0, 0, 0],
        scale: [1, 1, 1]
    },
    ...
])
```

Finally you can provide an object literal, where the `input` property is equivalent to the last 2 options, plus more that are already documented in the code.
```ts
const scene = rm.modelScene.static({
    input: 'my_model',
    ...
})
```

## Instantiating

Once you have set all of your [groups](#groups) after constructing the model scene class, you can call `instantiate` on it to actually process the model and place the objects.

```ts
const scene = rm.modelScene.static('my_model')

...

scene.instantiate()
```

***

This is an [asynchronous function](https://github.com/Swifter1243/ReMapper/wiki/High-Level-Overview#asynchronous-functions) and awaiting it will give you a report of the scene.

```ts
const scene = rm.modelScene.static('my_model')

...

const sceneInfo = await scene.instantiate()
```

If you're doing something that relies on this information, it's best to trigger the instantiation, let the I/O operations happen, and then wait for it when you really need it. For example, let's say we would like to log the count of all objects in every group:
```ts
const scene = rm.modelScene.static('my_model')

...

const scenePromise = scene.instantiate()

// do other stuff that doesn't rely on the scene info

const sceneInfo = await scenePromise
const groupInfo = [
    ...Object.entries(sceneInfo.objectGroupInfo),
    ...Object.entries(sceneInfo.trackGroupInfo)
]
groupInfo.forEach(([groupName, group]) => {
    console.log(`Group ${groupName} had ${group.count} objects instantiated!`)
})
```

# Model Objects

A "model" processed by a `ModelScene` composes of an array of `ModelObject`s, which are structured like so:
```ts
{
   position: [x,y,z] or [[x,y,z,t,easing?], ...],
   rotation: [x,y,z] or [[x,y,z,t,easing?], ...],
   scale: [x,y,z] or [[x,y,z,t,easing?], ...],
   color?: [r,g,b,a?]
   group?: string
}
```
* Note: `?` notates the element is optional

- `position`, `rotation`, and `scale` describe the position or movement of the object.
- `color` can be interpreted differently depending on the context of the model. For example, in [model to wall](Walls#model-to-wall) it encodes the color of the walls.
- `group` describes the name of the [group](#groups) this object will be represented by. If left undefined, it will target the default group.

Notice how there is no actual mesh/shape information in a model, it is up to the groups of model objects to represent the object. If you're wondering why you're exporting objects using the [blender exporter](https://github.com/Swifter1243/ReMapper-Blender-Exporter) and they aren't showing up correctly, it is likely because their corresponding group is either absent or the object representing them in-game doesn't visually line up.

# Groups

Every time a `ModelObject` references a group, it is expected to be "represented" by that group. Here are the different types of ways model objects can be represented:
- Track groups: Animate a track with the model object's movement. There should only be one model object per model with this group name.
- Object groups: Create and animate a geometry/environment object with the model object's movement.

Groups also come with a `transform` property, which describe a static `position`, `rotation`, and `scale` to apply before the model object's movements get applied.

* Tip: If you would like to help fit your geometry/environment objects to a unit cube, use the `rm.debugFitObjectToUnitCube` function which will spawn the object and let you inspect how closely each side fits to each face of the cube.

```ts
// Let's try to fit the BTS pillar to a unit cube.
const object = rm.environment({
    id: rm.regex().start().add('PillarPair').separate().add('PillarL').separate().add('Pillar').end(),
    lookupMethod: 'Regex',
})

// I have adjusted this transform until it looked right
const transform: rm.Transform = {
    scale: [0.285714, 0.008868, 0.285714],
    position: [0, 0.4999, 0],
}

rm.debugFitObjectToUnitCube(object, transform)
```

![image](https://github.com/user-attachments/assets/7e431551-f10f-4c8b-b77d-a13ee82ded61)

## Creating Groups

To add a track group to the scene, simply provide the track you wish to effect, it will also be the group name.
```ts
scene.setTrackGroup('track')
```

To add an object group to the scene, you pass the group name and group object.
```ts
scene.setObjectGroup('cubes', rm.geometry({
    type: 'Cube'
}))
```

You also have the option to provide a transform for the group.
```ts
scene.setObjectGroup('cubes', rm.geometry({
    type: 'Cube'
}), {
    position: [0, 10, 0]
})
```

```ts
scene.setTrackGroup('track', {
    position: [0, 10, 0]
})
```

Object groups also accept `EnvironmentModelPiece`s, which summarize an environment object's `id`, `lookupMethod` required to create it, and the `transform` to fit it to a unit cube. Some are available in the `rm.ENVIRONMENT_MODEL_PIECES` constant.
```ts
scene.setObjectGroup('cubes', rm.ENVIRONMENT_MODEL_PIECES.BTS.PILLAR)
```

The default group (when the `group` property on a `ModelObject` isn't defined) is an object group, and you can call `setDefaultObjectGroup` to set it.
```ts
scene.setDefaultObjectGroup(rm.geometry({
    type: 'Cube'
}))
```
