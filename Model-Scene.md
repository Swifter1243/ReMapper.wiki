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

## Creating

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
