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

Getting a transformation from world space to local space for walls can be quite hairy. It's a complicated mixture of world offsets and local offsets. It's also treated differently depending on whether static or animated scale (scale defined in the `animation` object) is being used.

Static scale will scale the object from it's bottom-left-front corner, like so:

![static scale (copy)](https://github.com/Swifter1243/ReMapper/assets/61858676/80e1ecee-bcbc-4967-bf4f-47a5ca8b96e2)

Animated scale will scale the object from it's bottom-front edge at the middle, like so:

![animated scale (copy)](https://github.com/Swifter1243/ReMapper/assets/61858676/55737204-118d-4152-b375-c20ad4cee8bf)

The goal of the `rm.worldToWall` function is to provide the necessary local scale and position given a desired transform in world space. For simplicity's sake, either static or animated position must be default. Depending on which one is being used, the `animated` property will be set in the `worldToWall` function.


