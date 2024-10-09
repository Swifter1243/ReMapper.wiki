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