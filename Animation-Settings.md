# Animation Settings

An `AnimationSettings` object contains information about how an animation should be processed.

You can create one like so:
```ts
const animationSettings = new rm.AnimationSettings()
```

There are 2 properties you can set on it:

- `bakeSampleFrequency` - If this animation is baked using the [baking system](Animation-Baking), this is how many keyframes to sample.

- `optimizer` - This is an [OptimizeSettings](#optimizer) object for the animation. One is created automatically for you.

# Optimizer

When an animation is "optimized", it is essentially trying to remove as many keyframes as possible that don't contribute to the final look of the animation too much.

An `OptimizeSettings` object describes how the animation should be optimized.

You can create one like so:
```ts
const optimizeSettings = new rm.OptimizeSettings()
```

There are a couple properties you can set on it:

- `disabled` - Whether the animation will be optimized.
- `performanceLog` - Whether to log the percentage of keyframes that were removed by the optimizer.
- `optimizeDuplicates` - Whether to run an [optimize function](#optimize-functions) that removes adjacent keyframes that have the same value.
- `optimizeSimilarPoints` - An object that has options for an [optimize function](#optimize-functions) that removes keyframes that are similar in value to each other.
```ts
{
    active: true,
    differenceThreshold: 1,
    timeDifferenceThreshold: 0.001
}
```
- `optimizeSimilarPointsSlope` - An object that has options for an [optimize function](#optimize-functions) that removes keyframes that are not contributing to the path of the animation. 

![alt text](<images/optimize similar points slope.png>)

```ts
{
    active: true,
    differenceThreshold: 0.03,
    timeDifferenceThreshold: 0.025,
    yInterceptDifferenceThreshold: 0.5
}
```
- `additionalOptimizers` - Custom [optimize functions](#optimize-functions) to run on all the keyframes.
- `passes` - How many times to run all of the [optimize functions](#optimize-functions).

## Optimize Functions

`OptimizeFunction`s are functions that run on each keyframe in an animation and determine whether it should be kept.

Since we are typically not trying to remove the edge-most keyframes, it is run only on the keyframes between the first and last keyframe.
\*Unless there are only 2 keyframes, than it's run on the last one.

It gets information about the left keyframe, current keyframe, and right keyframe if the animation size is greater than 2.

If the keyframe is supposed to be removed, return it.

```ts
(
    pointA: rm.KeyframeInfo,
    pointB: rm.KeyframeInfo,
    pointC: rm.KeyframeInfo | undefined,
) => rm.KeyframeInfo | undefined
```

`KeyframeInfo` is an object that contains information about the keyframe it represents.

```ts
{
    readonly values: ReadonlyArray<number>
    readonly time: number
    readonly hasFlags: boolean
    readonly original: InnerKeyframeBoundless
}
```