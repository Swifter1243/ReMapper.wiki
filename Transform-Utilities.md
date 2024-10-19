# Transform

The `rm.Transform` type in ReMapper is used to represent a position, rotation, and scale.
```ts
type Transform = {
    position?: rm.Vec3,
    rotation?: rm.Vec3,
    scale?: rm.Vec3
}
```

All properties are optional. The default values for each property are:
- `position`: `[0, 0, 0]`
- `rotation`: `[0, 0, 0]`
- `scale`: `[1, 1, 1]`

There's also `rm.AnimatedTransform` which is structured similarly, but allows keyframes. (See [keyframe definitions](Keyframes#keyframe-definitions))

```ts
type AnimatedTransform = {
    position?: rm.RawKeyframesVec3,
    rotation?: rm.RawKeyframesVec3,
    scale?: rm.RawKeyframesVec3
}
```

# Utilities

* `rm.combineTransforms` takes in a child and parent transform and returns the result of applying the parent to the child.
```ts
rm.combineTransforms({
    position: [0, 10, 0]
}, {
    scale: [2, 2, 2]
})
/*
{
    position: [0, 20, 0],
    rotation: [0, 0, 0],
    scale: [2, 2, 2]
}
*/
```

You also have the option to pass in an `anchor` value. This will perform the transformation as though this position was the origin.
```ts
rm.combineTransforms({
    position: [0, 10, 0]
}, {
    scale: [2, 2, 2]
}, [0, 10, 0])
/*
{
    position: [0, 10, 0],
    rotation: [0, 0, 0],
    scale: [2, 2, 2]
}
*/
```

* `rm.emulateParent` works much like `rm.combineTransforms`, but it allows animated transforms as well. It will attempt to use `rm.combineTransforms`, unless one of the transforms are animated. In that case, it will use the [baking system](Animation-Baking).

```ts
rm.emulateParent({
    position: [0, 10, 0],
}, {
    scale: [
        [1, 1, 1, 0],
        [2, 2, 2, 1],
    ],
})
/*
{
    position: [
        [0, 10, 0, 0],
        [0, 20, 0, 1]
    ],
    rotation: [
        [0, 0, 0, 0],
        [0, 0, 0, 1]
    ],
    scale: [
        [1, 1, 1, 0],
        [2, 2, 2, 1],
    ],
}
*/
```

* `rm.applyTransformToPoint` takes in a point and a transform and returns the result of applying the transform to the point.
```ts
rm.applyTransformToPoint([0, 0, 10], {
    position: [0, 20, 0],
    rotation: [0, 90, 0]
}) // ~ [10, 20, 0]
```

Similarly to `rm.combineTransforms`, you can provide an `anchor` value. This will perform the transformation as though this position was the origin.
```ts
rm.applyTransformToPoint([0, 0, 10], {
    position: [0, 20, 0],
    rotation: [0, 90, 0]
}, [0, 0, 10]) // ~ [0, 20, 10]
```