# Utilities

"Rotations" in ReMapper use an `rm.Vec3` to represent an Euler rotation (in degrees).

`[number, number, number]`

***

* `rm.rotatePoint` takes in a point (`rm.Vec3`) and a rotation (`rm.Vec3`) and rotates the point around the origin (0,0,0).
```ts
rm.rotatePoint([0, 0, 1], [0, 90, 0]) // ~ [1, 0, 0]
```

Optionally, you can also provide a third `anchor` argument (`rm.Vec3`) to rotate around instead.
```ts
rm.rotatePoint([0, 0, 1], [0, 90, 0], [0, 0, 0.5]) // ~ [0.5, 0, 0.5]
```

* `rm.lookAt` takes two `rm.Vec3`s, one for the "eye" position, and one for the "target" position. The rotation to look towards the target from the eye is returned.
```ts
rm.lookAt([0, 0, 1], [1, 0, 1]) // ~ [0, 90, 0]
```