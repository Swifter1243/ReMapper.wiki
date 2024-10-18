# Prerequisites

You should learn about point definitions in the heck schema and it's definition of easings before continuing: https://github.com/Aeroluna/Heck/wiki/Animation#point-definitions

# Type

The `rm.EASE` type includes every easing that can be used in Heck animations.

![alt text](<images/easing autocomplete.png>)

# Functions

All easing functions are implemented in ReMapper and are available in the `rm.easing` namespace.

![alt text](<images/easing functions.png>)

They take in a value between 0-1 and return a value between 0-1 which has been effected by the easing.

```ts
rm.easing.easeOutExpo(0.5) // 0.96875
```

--- 

There is also `rm.applyEasing` function which takes in an `rm.EASE` and a value between 0-1 and returns the result of running the value through the corresponding easing function.

```ts
rm.applyEasing('easeOutExpo', 0.5) // 0.96875
```