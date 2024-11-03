# Prerequisites

- This guide is based on the point definition section of the Heck schema, which you should read first. https://github.com/Aeroluna/Heck/wiki/Animation#point-definitions

# What are points?

"Points" refer to a collection of data describing how values change over time on an object. For example, all properties inside of the `animation` property on an [individual path animation](Tracks-and-Animation#individual-path-animation) are a collection of points.

## Point Forms

Points have 2 forms: "Simple" and "Complex".

"Simple" is just a static value:
```ts
animation: {
   position: [x, y, z]
}
```

"Complex" is a collection of values with corresponding times and interpolations:
```ts
animation: {
   position: [
      [x, y, z, t, flags?],
      ...
   ]
}
```

***

In order to easily switch between them, `rm.complexifyPoints` and `rm.simplifyPoints` exist.

`complexifyPoints` will take simple points and return a homogeneous complex array by adding a `t` value of 0. If the points are already complex, the original array is returned.
```ts
rm.complexifyPoints([0,0,0]) // [[0,0,0,0]]
rm.complexifyPoints([[0,0,0,1]]) // [[0,0,0,1]]
```

`simplifyPoints` will take complex points and attempt to simplify them. If they can't be simplified, the original array is returned.
```ts
rm.simplifyPoints([0,0,0]) // [0,0,0]
rm.simplifyPoints([[0,0,0,0]]) // [0,0,0]
rm.simplifyPoints([[0,0,0,1]]) // [[0,0,0,1]]
```

***

You can check if points are simple or complex with `rm.arePointsSimple`
```ts
rm.arePointsSimple([0,0,0]) // true
rm.arePointsSimple([[0,0,0,0]]) // false
```

## Point Type Groups

Point type groups describe what forms of points are allowed. There are 4 main groups of point types: "Complex", "Inner", "Raw", and "Difficulty".

"Complex" points allow complex points [as described above](#point-forms).
```ts
const p1: rm.ComplexPointsVec3 = [[0,0,0,0,'easeOutExpo']]
```

"Inner" points allow a single inner point from complex points.
```ts
const p1: rm.InnerPointVec3 = [0,0,0,0,'easeOutExpo']
```

"Raw" points allow complex points and simple points.
```ts
const p1: rm.RawPointsVec3 = [[0,0,0,0,'easeOutExpo']]
const p2: rm.RawPointsVec3 = [0,0,0]
```

"Difficulty" points allow complex points, simple points, or a string to reference a point definition on the difficulty..
```ts
const p1: rm.DifficultyPointsVec3 = [[0,0,0,0,'easeOutExpo']]
const p2: rm.DifficultyPointsVec3 = [0,0,0]
const p3: rm.DifficultyPointsVec3 = 'definition'
```

* Note: There is no "simple" type group because that ends up just being the tuple itself. E.g. `SimplePointsVec3` would end up just being `Vec3`.

## Point Tuples

A point "tuple" describes how many values are being animated. There are 5 types of point tuples: "Linear", "Vec3", "Vec4", "Any", and "Boundless".

"Linear" points animate only one value. (e.g. dissolve)

```ts
const p1: rm.RawPointsLinear = [[0, 0, 'easeOutExpo']]
const p2: rm.RawPointsLinear = [0]
```

"Vec3" points animate three values. (e.g. position)

```ts
const p1: rm.RawPointsVec3 = [[0, 0, 0, 0, 'easeOutExpo']]
const p2: rm.RawPointsVec3 = [0, 0, 0]
```

"Vec4" points animate four values. (e.g. color)

```ts
const p1: rm.RawPointsVec4 = [[0, 0, 0, 0, 0, 'easeOutExpo']]
const p2: rm.RawPointsVec4 = [0, 0, 0, 0]
```

"Any" points allow all of these, but not anything that isn't Linear, Vec3, or Vec4.

```ts
const p1: rm.RawPointsAny = [0]
const p2: rm.RawPointsAny = [0, 0] // error
const p3: rm.RawPointsAny = [0, 0, 0]
const p4: rm.RawPointsAny = [0, 0, 0, 0]
```

"Boundless" points allow any size of points, and does not enforce consistent sizes between points. It handles [runtime points](#runtime-points) by allowing any possible properties.

```ts
const p: rm.RuntimeRawPointsBoundless = [
    ['baseLeftHandLocalPosition', ['baseEnvironmentColor0Boost', 'opMul'], 0], // vec3 and vec4
    [0, 0], // linear
    [0, 0, 0, 'easeInBack'], // vec2, which doesn't exist
]
```

## Runtime Points

Because of the [modifier system](https://github.com/Aeroluna/Heck/wiki/Modifiers), points can reference values that won't be evaluated until runtime. This makes it impossible to perform certain operations on them such as [getting values at a given time](#get-values-at-time).

In order to distinguish these types of points, "Runtime" can be appended to any of the point types:
```ts
const p: rm.RuntimeRawPointsVec3 = [
    ['baseHeadLocalPosition', [0, 0, 100, 'opMul'], 0],
    ['baseHeadLocalPosition', 1],
]
```

If you have points that are typed as runtime but you want to perform logic on them as if they were non-runtime, you can use `rm.arePointsRuntime` to check and then downcast.

```ts
const p: rm.RuntimeRawPointsVec3 = [0, 0, 0]

if (rm.arePointsRuntime(p)) {
    const absoluteP = p as rm.RawPointsVec3
    const values = rm.getPointValuesAtTime('position', absoluteP, 0)
    console.log(values)
}
```

# Manipulation

## Get/Set Values
Get/Set the values (`[...]` in `[..., t]`) of an inner point.

```ts
const p: rm.InnerPointVec3 = [1, 2, 3, 0, 'easeInExpo']
rm.getPointValues(p) // [1, 2, 3]

rm.setPointValues(p, [0, 0, 0])
// k = [0, 0, 0, 0, 'easeInExpo']
```

## Get Values At Time
You can use `rm.getPointValuesAtTime` to get the values of points at a given time in the animation. The property being animated must be provided as it's important to the context of how the point should be interpolated.

```ts
const p: rm.RawPointsVec3 = [
    [0, 300, 0, 0],
    [0, 0, 0, 1],
]

const values = rm.getPointValuesAtTime('position', p, 0.5) // [0, 150, 0]
```

Notice how using `rotation` instead causes a spherical interpolation between -180 and 180.

```ts
const p: rm.RawPointsVec3 = [
    [0, 300, 0, 0], // interpreted as the coterminal angle -60
    [0, 0, 0, 1],
]

const values = rm.getPointValuesAtTime('rotation', p, 0.5) // [0, -30, 0]
```

## Get/Set Point Time
Get/Set the time (`t` in `[..., t]`) of an inner point.

```ts
const p: rm.InnerPointVec3 = [1, 2, 3, 0, 'easeInExpo']
rm.getPointTime(p) // 0

rm.setPointTime(p, 0.5)
// k = [1, 2, 3, 0.5, 'easeInExpo']
```

You can also get the index of the time.

```ts
const p1: rm.InnerPointVec3 = [1, 2, 3, 0, 'easeInExpo']
rm.getPointTimeIndex(p1) // 3

const p2: rm.InnerPointLinear = [1, 0, 'easeInExpo']
rm.getPointTimeIndex(p2) // 1
```

## Get/Set Point Flags
Get/Set the easing of a point.

```ts
const p: rm.InnerPointVec3 = [1, 2, 3, 0, 'easeInExpo']
rm.getPointEasing(p) // 'easeInExpo'

rm.setPointEasing(p, undefined)
// p = [1, 2, 3, 0]

rm.setPointEasing(p, 'easeInBounce')
// p = [1, 2, 3, 0, 'easeInBounce']
```

This example works verbatim for `rm.getPointSpline`. It works similarly for `rm.setPointHSVLerp` and `rm.getPointHSVLerp`, but it uses a boolean value since it's either there or it's not.

***
Get/Set a flag on a point. This can be easings, splines, HSVlerp, or anything else that ends up being a thing.

`rm.setPointFlag` lets you either add a flag or replace an old one with a new one if possible. If the `old` parameter isn't defined, it will just ensure a flag exists.

```ts
const p: rm.InnerPointVec3 = [1, 2, 3, 0, 'easeInExpo']
rm.setPointFlag(p, 'lerpHSV')
// p = [1, 2, 3, 0, 'easeInExpo', 'lerpHSV']

rm.setPointFlag(p, 'lerpHSV')
// p = [1, 2, 3, 0, 'easeInExpo', 'lerpHSV'] same thing
```

If you define `old`, it will replace a previous flag that contains `old` in the string.

```ts
const p: rm.InnerPointVec3 = [1, 2, 3, 0, 'easeInExpo']
rm.setPointFlag(p, 'lerpHSV', 'ease') // 'easeInExpo' contains 'ease', so it will replace.
// p = [1, 2, 3, 0, 'lerpHSV']
```

If you define `exact`, it will determine if `old` (or `value` if it's defined) is used to exactly match a flag it can replace.

```ts
const p: rm.InnerPointVec3 = [1, 2, 3, 0, 'easeInExpo']
rm.setPointFlag(p, 'lerpHSV', 'ease', true) // 'ease' won't match 'easeInExpo' exactly, so it won't replace.
// p = [1, 2, 3, 0, 'easeInExpo', 'lerpHSV']
```

If you set `value` to `undefined`, it will try to remove the flag it finds instead. `value` can only be undefined if `old` is provided so it knows what to replace.

```ts
const p: rm.InnerPointVec3 = [1, 2, 3, 0, 'lerpHSV', 'easeInExpo']
rm.setPointFlag(p, undefined) // error
rm.setPointFlag(p, undefined, 'lerpHSV', true) // exactly match 'lerpHSV'
// p = [1, 2, 3, 0, 'easeInExpo']
```

***
You can also use `rm.getPointFlagIndex` to get the index of a flag if it exists. It will return `-1` if it does not.

```ts
const p: rm.InnerPointVec3 = [1, 2, 3, 0, 'easeInExpo']
rm.getPointFlagIndex(p, 'lerpHSV') // -1
rm.getPointFlagIndex(p, 'easeInExpo') // 4
```

`exact` (true by default) will determine whether `flag` should be matched exactly.

```ts
const p: rm.InnerPointVec3 = [1, 2, 3, 0, 'easeInExpo']
rm.getPointFlagIndex(p, 'ease', true) // -1
rm.getPointFlagIndex(p, 'ease', false) // 4
```

## Iterate Points
`rm.iteratePoints` will let you manipulate individual elements of each point without worrying about if they're simple or complex.

```ts
const p1: rm.RawPointsVec3 = [1, 2, 3]
rm.iteratePoints(p1, (x) => {
    x[1] = 4
})
// p1 = [1, 4, 3]

const p2: rm.RawPointsVec3 = [[1, 2, 3, 0], [0, 0, 0, 1]]
rm.iteratePoints(p2, (x) => {
    x[1] = 4
})
// p2 = [[1, 4, 3, 0], [0, 4, 0, 1]]
```

It also passes an `index` parameter into the callback for the position of the current point in the root array. Simple points always return `0` for this.

```ts
const p: rm.RawPointsVec3 = [[1, 2, 3, 0], [0, 0, 0, 1]]
rm.iteratePoints(p, (x, i) => {
    console.log(i) // 0, then 1
})
```
