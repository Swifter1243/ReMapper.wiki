# Utilities

"Rotations" in ReMapper use an `rm.Vec3` to represent an Euler rotation (in degrees).

`[number, number, number]`

***

* `rm.rotatePoint` takes in a point and a rotation. The result of rotating the point around (0,0,0) is returned.
```ts
rm.rotatePoint([0, 0, 1], [0, 90, 0]) // ~ [1, 0, 0]
```

Optionally, you can also provide a third `anchor` argument to rotate around instead.
```ts
rm.rotatePoint([0, 0, 1], [0, 90, 0], [0, 0, 0.5]) // ~ [0.5, 0, 0.5]
```

* `rm.lookAt` takes in an eye position and a target position. The rotation to look towards the target from the eye is returned.
```ts
rm.lookAt([0, 0, 1], [1, 0, 1]) // ~ [0, 90, 0]
```

* `rm.combineRotations` takes in two rotations and returns a new rotation, which is the result of performing both of them.
```ts
rm.combineRotations([90, 0, 0], [180, 90, 0]) // ~ [-90, 90, 0]
```

* `rm.toRadians` and `rm.toDegrees` take in rotations that are either in radians or degrees, and converts them respectively.
```ts
const degrees = rm.vec(0, -180, 180)
const radians = rm.toRadians(degrees) // ~ [0, -3.14, 3.14]
rm.toDegrees(radians) // ~ [0, -180, 180]
```

You can also provide a single `number` to convert.
```ts
const degrees = 180
const radians = rm.toRadians(degrees) // ~ 3.14
rm.toDegrees(radians) // ~ 180
```