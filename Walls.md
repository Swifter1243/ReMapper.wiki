# Creating

Walls can be created [like any other beatmap object](https://github.com/Swifter1243/ReMapper/wiki/Beatmap-Objects#creating): 

```ts
rm.wall({
    width: 2,
    height: 2,
    x: 0,
    y: 1,
    color: [0,0,0]
}).push()
```

An `AbstractDifficulty` has a `walls` array instead of an `obstacles` array. If more obstacles end up being a thing, they will have separate arrays too.

# World To Wall

Getting a transformation from world space to local space for walls can be quite hairy. It's a complicated mixture of world offsets and local offsets. It's also treated differently depending on whether size or animated scale (scale defined in the `animation` object) is being used.

Size will scale the object from it's bottom-left-front corner, like so:

![static scale (copy)](https://github.com/Swifter1243/ReMapper/assets/61858676/3c730535-5fca-4413-9ef5-77b71f309358)

Animated scale will scale the object from it's bottom-front edge at the middle, like so:

![animated scale (copy)](https://github.com/Swifter1243/ReMapper/assets/61858676/746ea162-41f6-4ec6-b8b8-580d666e409f)

The goal of the `rm.worldToWall` function is to provide the necessary local scale and position given a desired transform in world space. For simplicity's sake, either size or animated scale must be default. Depending on which one is being used, the `animated` property will be set in the `worldToWall` function.

## Output Interpretation
Here I'll show you can take some desired transform `transform`, and apply it to a wall.

If we're using size, this is how the data from `worldToWall` is to be interpreted:
```ts
const transform: rm.Transform = {
    position: [0, 0, 0],
    rotation: [0, 90, 0],
    scale: [2, 2, 2]
}
const wtw = rm.worldToWall(transform, false)

rm.wall({
    life: 69420,
    lifeStart: 0,
    size: wtw.scale,
    coordinates: [0, 0], // removes any lane offsets to the wall
    animation: {
        definitePosition: wtw.position,
        localRotation: transform.rotation,
    },
}).push()
```

If we're using an animated scale instead, we interpret the result like so:

```ts
const transform: rm.Transform = {
    position: [0, 0, 0],
    rotation: [0, 90, 0],
    scale: [2, 2, 2],
}
const wtw = rm.worldToWall(transform, true)

rm.wall({
    life: 69420,
    lifeStart: 0,
    size: [1, 1, 1], // size MUST be 1
    coordinates: [0, 0],
    animation: {
        scale: wtw.scale, // scale is instead used in here
        definitePosition: wtw.position,
        localRotation: transform.rotation,
    },
}).push()
```