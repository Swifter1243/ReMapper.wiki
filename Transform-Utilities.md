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