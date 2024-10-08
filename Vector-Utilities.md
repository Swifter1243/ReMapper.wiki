# Prerequisites
You should know about what vectors are mathematically. Here is a great resource where you can learn about them: https://www.youtube.com/watch?v=fNk_zzaMoSs

# Utilities

"Vectors" are not a special class in ReMapper, they are just an array of values. ReMapper provides a couple types for vectors:
* `rm.Vec3` - `[number, number, number]`
* `rm.Vec4` - `[number, number, number, number]`

***

* `rm.areVectorsEqual` will simply check 2 vectors of the same length against each other to see if their elements are all equal.
```ts
const arr1 = [1, 2, 3]
const arr2 = [1, 2, 3]
const arr3 = [2, 2, 3]

rm.areVectorsEqual(arr1, arr2) // true
rm.areVectorsEqual(arr2, arr3) // false
```

You may also provide a third parameter `leniency` which will describe the maximum difference between numbers that are allowed for them to still be considered "equal".
```ts
const arr1 = [1, 2, 3]
const arr2 = [1, 2, 3.5]

rm.areVectorsEqual(arr1, arr2, 0.5) // true
rm.areVectorsEqual(arr1, arr2, 0.25) // false
```

* `rm.magnitude` will calculate the magnitude of a vector.
```ts
rm.magnitude([1, 0, 0]) // 1
rm.magnitude([1, 1, 0]) // 1.414..
```

* `rm.distance` will take in two vectors A and B and return the magnitude of `(A - B)`.
```ts
rm.distance([1, 0, 0], [3, 0, 0]) // 2
```