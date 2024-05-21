# Keyframe Definitions

"Keyframes" refer to a collection of data describing how values change over time on an object. For example, all properties inside of the `animation` property on an [individual path animation](Tracks-and-Animation#individual-path-animation) are a collection of keyframes. 



## Keyframes have 2 forms: **Simple** and **Complex**.

**Simple** is just a static value:
```ts
animation: {
   position: [0,0,0]
}
```

**Complex** is a collection of values with corresponding times and interpolations:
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

`complexifyKeyframes` will take simple keyframes and make a homogeneous complex array by adding a `t` value of 0. If the keyframes are already complex, nothing happens.
```ts
const k1 = rm.complexifyKeyframes([0,0,0]) // [[0,0,0,0]]
const k2 = rm.complexifyKeyframes([[0,0,0,1]]) // [[0,0,0,1]]
```

`simplifyKeyframes` will take complex keyframes and attempt to simplify them. If they can't be simplified, nothing happens.
```ts
const k1 = rm.simplifyKeyframes([0,0,0]) // [0,0,0]
const k2 = rm.simplifyKeyframes([[0,0,0,0]]) // [0,0,0]
const k3 = rm.simplifyKeyframes([[0,0,0,1]]) // [[0,0,0,1]]
```

***

You can check if keyframes are simple or complex with `rm.areKeyframesSimple`
```ts
const k1 = rm.areKeyframesSimple([0,0,0]) // true
const k2 = rm.areKeyframesSimple([[0,0,0,0]]) // false
```