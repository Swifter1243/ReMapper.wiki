## This guide is based on the [Point Definition](https://github.com/Aeroluna/Heck/wiki/Animation#point-definitions) section of the Heck schema.

# Keyframe Definitions

"Keyframes" refer to a collection of data describing how values change over time on an object. For example, all properties inside of the `animation` property on an [individual path animation](Tracks-and-Animation#individual-path-animation) are a collection of keyframes. 

What ReMapper refers to as "keyframes", the official Heck schema refers to as "point definitions". This is to make the distinction between "point definitions" stored in the difficulty, and "point definitions" stored in events/objects which are directly used for animation.



## Keyframe Forms

Keyframes have 2 forms: "Simple" and "Complex".

"Simple" is just a static value:
```ts
animation: {
   position: [0,0,0]
}
```

"Complex" is a collection of values with corresponding times and interpolations:
```ts
animation: {
   position: [
      [0, 0, 0, 0],
      [0, 10, 0, 0.3],
      [0, 3, 0, 0.7, 'easeInOutExpo']
   ]
}
```

***

In order to easily switch between them, `rm.complexifyKeyframes` and `rm.simplifyKeyframes` exist.

`complexifyKeyframes` will take simple keyframes and return a homogeneous complex array by adding a `t` value of 0. If the keyframes are already complex, the original array is returned.
```ts
rm.complexifyKeyframes([0,0,0]) // [[0,0,0,0]]
rm.complexifyKeyframes([[0,0,0,1]]) // [[0,0,0,1]]
```

`simplifyKeyframes` will take complex keyframes and attempt to simplify them. If they can't be simplified, the original array is returned.
```ts
rm.simplifyKeyframes([0,0,0]) // [0,0,0]
rm.simplifyKeyframes([[0,0,0,0]]) // [0,0,0]
rm.simplifyKeyframes([[0,0,0,1]]) // [[0,0,0,1]]
```

***

You can check if keyframes are simple or complex with `rm.areKeyframesSimple`
```ts
rm.areKeyframesSimple([0,0,0]) // true
rm.areKeyframesSimple([[0,0,0,0]]) // false
```

## Keyframe Type Groups

Keyframe type groups describe what forms of keyframes are allowed. There are 4 main groups of keyframe types: "Complex", "Inner", "Raw", and "Point Definition".

"Complex" keyframes allow complex keyframes [as described above](#keyframe-forms).
```ts
const k1: rm.ComplexKeyframesVec3 = [[0,0,0,0,'easeOutExpo']]
```

"Inner" keyframes allow a single inner keyframe from complex keyframes.
```ts
const k1: rm.InnerKeyframeVec3 = [0,0,0,0,'easeOutExpo']
```

"Raw" keyframes allow complex keyframes and simple keyframes.
```ts
const k1: rm.RawKeyframesVec3 = [[0,0,0,0,'easeOutExpo']]
const k2: rm.RawKeyframesVec3 = [0,0,0]
```

"Point Definition" keyframes allow complex keyframes, simple keyframes, and strings for point definitions.
```ts
const k1: rm.PointDefinitionVec3 = [[0,0,0,0,'easeOutExpo']]
const k2: rm.PointDefinitionVec3 = [0,0,0]
const k3: rm.PointDefinitionVec3 = 'definition'
```

* Note: There is no "simple" type group because that ends up just being the tuple itself. E.g. `SimpleKeyframesVec3` would end up just being `Vec3`.

## Keyframe Tuples

A keyframe "tuple" describes how many values are being animated. There are 5 types of keyframe tuples: "Linear", "Vec3", "Vec4", "Any", and "Boundless".

"Linear" keyframes animate only one value. (e.g. dissolve)
```ts
const k1: rm.RawKeyframesLinear = [[0,0,'easeOutExpo']]
const k2: rm.RawKeyframesLinear = [0]
```

"Vec3" keyframes animate three values. (e.g. position)
```ts
const k1: rm.RawKeyframesVec3 = [[0,0,0,0,'easeOutExpo']]
const k2: rm.RawKeyframesVec3 = [0,0,0]
```

"Vec4" keyframes animate four values. (e.g. color)
```ts
const k1: rm.RawKeyframesVec4 = [[0,0,0,0,0,'easeOutExpo']]
const k2: rm.RawKeyframesVec4 = [0,0,0,0]
```

"Any" keyframes allow all of these, but not anything that isn't Linear, Vec3, or Vec4.
```ts
const k1: rm.RawKeyframesAny = [0]
const k2: rm.RawKeyframesAny = [0,0] // error
const k3: rm.RawKeyframesAny = [0,0,0]
const k4: rm.RawKeyframesAny = [0,0,0,0]
```

"Boundless" keyframes allow any size of keyframes, and does not enforce consistent sizes between keyframes. It handles [runtime keyframes](#runtime-keyframes) by allowing any possible properties.
```ts
const k: rm.RuntimeRawKeyframesBoundless = [
    ['baseLeftHandLocalPosition', ['baseEnvironmentColor0Boost', 'opMul'], 0], // vec3 and vec4
    [0, 0], // linear
    [0, 0, 0, 'easeInBack'], // vec2, which doesn't exist
]
```

## Runtime Keyframes

Because of the [modifier system](https://github.com/Aeroluna/Heck/wiki/Modifiers), keyframes can reference values that won't be evaluated until runtime. This makes it impossible to perform certain operations on them such as [getting values at a given time](#get-values-at-time).

In order to distinguish these types of keyframes, "Runtime" can be appended to any of the keyframe types:
```ts
const k: rm.RuntimeRawKeyframesVec3 = [
    ['baseHeadLocalPosition', [0, 0, 100, 'opMul'], 0],
    ['baseHeadLocalPosition', 1],
]
```

If you have keyframes that are typed as runtime but you want to perform logic on them as if they were non-runtime, you can use `rm.areKeyframesRuntime` to check and then downcast.
```ts
const k: rm.RuntimeRawKeyframesVec3 = [0, 0, 0]

if (rm.areKeyframesRuntime(k)) {
    const absoluteK = k as rm.RawKeyframesVec3
    const values = rm.getValuesAtTime('position', absoluteK, 0)
    console.log(values)
}
```

# Manipulation

## Get/Set Values
Get/Set the values (`[...]` in `[..., t]`) of an inner keyframe.
```ts
const k: rm.InnerKeyframeVec3 = [1, 2, 3, 0, 'easeInExpo']
rm.getKeyframeValues(k) // [1, 2, 3]

rm.setKeyframeValues(k, [0, 0, 0])
// k = [0, 0, 0, 0, 'easeInExpo']
```

## Get Values At Time
You can use `rm.getKeyframeValuesAtTime` to get the values of keyframes at a given time in the animation. The property being animated must be provided as it's important to the context of how the keyframes should be interpolated.
```ts
const k: rm.RawKeyframesVec3 = [
    [0, 300, 0, 0],
    [0, 0, 0, 1],
]

const values = rm.getKeyframeValuesAtTime('position', k, 0.5) // [0, 150, 0]
```

Notice how using `rotation` instead causes a spherical interpolation between -180 and 180.
```ts
const k: rm.RawKeyframesVec3 = [
    [0, 300, 0, 0], // interpreted as the coterminal angle -60
    [0, 0, 0, 1],
]

const values = rm.getKeyframeValuesAtTime('rotation', k, 0.5) // [0, -30, 0]
```

## Get/Set Keyframe Time
Get/Set the time (`t` in `[..., t]`) of an inner keyframe.
```ts
const k: rm.InnerKeyframeVec3 = [1, 2, 3, 0, 'easeInExpo']
rm.getKeyframeTime(k) // 0

rm.setKeyframeTime(k, 0.5)
// k = [1, 2, 3, 0.5, 'easeInExpo']
```

You can also get the index of the time.
```ts
const k1: rm.InnerKeyframeVec3 = [1, 2, 3, 0, 'easeInExpo']
rm.getKeyframeTimeIndex(k1) // 3

const k2: rm.InnerKeyframeLinear = [1, 0, 'easeInExpo']
rm.getKeyframeTimeIndex(k2) // 1
```

## Get/Set Keyframe Flags
Get/Set the easing of a keyframe.
```ts
const k: rm.InnerKeyframeVec3 = [1, 2, 3, 0, 'easeInExpo']
rm.getKeyframeEasing(k) // 'easeInExpo'

rm.setKeyframeEasing(k, undefined)
// k = [1, 2, 3, 0]

rm.setKeyframeEasing(k, 'easeInBounce')
// k = [1, 2, 3, 0, 'easeInBounce']
```

This example works verbatim for `rm.getKeyframeSpline`. It works similarly for `rm.setKeyframeHSVLerp` and `rm.getKeyframeHSVLerp`, but it uses a boolean value since it's either there or it's not.

***
Get/Set a flag on a keyframe. This can be easings, splines, HSVlerp, or anything else that ends up being a thing.

`rm.setKeyframeFlag` lets you either add a flag or replace an old one with a new one if possible. If the `old` parameter isn't defined, it will just ensure a flag exists.
```ts
const k: rm.InnerKeyframeVec3 = [1, 2, 3, 0, 'easeInExpo']
rm.setKeyframeFlag(k, 'lerpHSV')
// k = [1, 2, 3, 0, 'easeInExpo', 'lerpHSV']

rm.setKeyframeFlag(k, 'lerpHSV')
// k = [1, 2, 3, 0, 'easeInExpo', 'lerpHSV'] same thing
```

If you define `old`, it will replace a previous flag that contains `old` in the string.
```ts
const k: rm.InnerKeyframeVec3 = [1, 2, 3, 0, 'easeInExpo']
rm.setKeyframeFlag(k, 'lerpHSV', 'ease') // 'easeInExpo' contains 'ease', so it will replace.
// k = [1, 2, 3, 0, 'lerpHSV']
```

If you define `exact`, it will determine if `old` (or `value` if it's defined) is used to exactly match a flag it can replace.
```ts
const k: rm.InnerKeyframeVec3 = [1, 2, 3, 0, 'easeInExpo']
rm.setKeyframeFlag(k, 'lerpHSV', 'ease', true) // 'ease' won't match 'easeInExpo' exactly, so it won't replace.
// k = [1, 2, 3, 0, 'easeInExpo', 'lerpHSV']
```

If you set `value` to `undefined`, it will try to remove the flag it finds instead. `value` can only be undefined if `old` is provided so it knows what to replace.
```ts
const k: rm.InnerKeyframeVec3 = [1, 2, 3, 0, 'lerpHSV', 'easeInExpo']
rm.setKeyframeFlag(k, undefined) // error
rm.setKeyframeFlag(k, undefined, 'lerpHSV', true) // exactly match 'lerpHSV'
// k = [1, 2, 3, 0, 'easeInExpo']
```

***
You can also use `rm.getKeyframeFlagIndex` to get the index of a flag if it exists. It will return `-1` if it does not.
```ts
const k: rm.InnerKeyframeVec3 = [1, 2, 3, 0, 'easeInExpo']
rm.getKeyframeFlagIndex(k, 'lerpHSV') // -1
rm.getKeyframeFlagIndex(k, 'easeInExpo') // 4
```

`exact` (true by default) will determine whether `flag` should be matched exactly.
```ts
const k: rm.InnerKeyframeVec3 = [1, 2, 3, 0, 'easeInExpo']
rm.getKeyframeFlagIndex(k, 'ease', true) // -1
rm.getKeyframeFlagIndex(k, 'ease', false) // 4
```

## Iterate Keyframes
`rm.iterateKeyframes` will let you manipulate individual elements of each keyframe without worrying about if they're simple or complex.
```ts
const k1: rm.RawKeyframesVec3 = [1, 2, 3]
rm.iterateKeyframes(k1, (x) => {
    x[1] = 4
})
// k1 = [1, 4, 3]

const k2: rm.RawKeyframesVec3 = [[1, 2, 3, 0], [0, 0, 0, 1]]
rm.iterateKeyframes(k2, (x) => {
    x[1] = 4
})
// k2 = [[1, 4, 3, 0], [0, 4, 0, 1]]
```

It also passes an `index` parameter into the callback for the position of the current keyframe in the root array. Simple keyframes always return `0` for this.
```ts
const k: rm.RawKeyframesVec3 = [[1, 2, 3, 0], [0, 0, 0, 1]]
rm.iterateKeyframes(k, (x, i) => {
    console.log(i) // 0, then 1
})
```
