# Prerequisites
You should know about what vectors are mathematically. Here is a great resource where you can learn about them: https://www.youtube.com/watch?v=fNk_zzaMoSs

# Utilities

"Vectors" are not a special class in ReMapper, they are just an array of values. ReMapper provides a couple types for vectors:
* `rm.Vec3` - `[number, number, number]`
* `rm.Vec4` - `[number, number, number, number]`

***

* `rm.areVectorsEqual` will simply check 2 vectors of the same length against each other to see if their elements are all equal.
```ts
rm.areVectorsEqual([1, 2, 3], [1, 2, 3]) // true
rm.areVectorsEqual([1, 2, 3], [0, 0, 0]) // false
```

You may also provide a third parameter `leniency` which will describe the maximum difference between numbers that are allowed for them to still be considered "equal".
```ts
rm.areVectorsEqual([2, 3], [2, 3.5], 0.5) // true
rm.areVectorsEqual([2, 3], [2, 3.5], 0.25) // false
```

* `rm.magnitude` will calculate the magnitude of a vector.
```ts
rm.magnitude([1, 0]) // 1
rm.magnitude([1, 1]) // 1.414..
```

* `rm.distance` will take in two vectors A and B and return the magnitude of `(B - A)`.
```ts
rm.distance([1, 0], [3, 2]) // 2.828...
```

* `rm.normalize` will take in a vector and return a vector in the same direction with a magnitude of 1.
```ts
rm.normalize([3, 1, 4]) // ~ [0.588, 0.196, 0.784]
```