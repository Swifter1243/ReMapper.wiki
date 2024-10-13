# Prerequisites

You should know about how base game lighting works before you jump into this. 
- Basic events: https://bsmg.wiki/mapping/map-format/lightshow.html#basic-events
- V3 Lighting: https://bsmg.wiki/mapping/basic-lighting.html#group-lighting-system-v3

# Basic Events

"Basic events" refer to what is basically known as "V2 lighting". They are considered legacy but the current modcharting paradigm still requires them for certain functions such as the `ILightWithId` functionality of [Environment and Geometry](https://github.com/Swifter1243/ReMapper/wiki/Environment-and-Geometry).

All deprecated basic events that have an equivalent V3 event in the actual beatmap (e.g. `BPMEvent`, `BoostEvent`) are converted on load to their V3 counterpart.

## Creating A Basic Event

All of the builder functions for basic events in ReMapper are stored under a `basicEvent` namespace for organization purposes:

![image](https://github.com/user-attachments/assets/e839456f-153f-402b-9f10-58c160c14576)

All basic events can be created either [using the object constructor](Beatmap-Objects#creating):
```ts
rm.basicEvent.rightLaserSpeed(map, {
    beat: 4,
    speed: 2,
    direction: rm.SpinDirection.CLOCKWISE
})
```

or by using their own special builder function with relevant parameters:
```ts
rm.basicEvent.rightLaserSpeed(map, 4, 2, rm.SpinDirection.CLOCKWISE)
```

there's also an `abstract` builder function which can be used to make any basic event, but it is typically unsafe.
```ts
rm.basicEvent.abstract(map, {
    beat: 4,
    customData: {
        speed: 2,
        direction: rm.SpinDirection.CLOCKWISE
    }
})
```

## Light IDs

To understand a lot of the upcoming concepts, we must first understand the concept of light IDs.

Light IDs are a community created concept for basic events and V2 lighting/environments. The goal is to allow certain lighting events to target specific lasers within a "group" (back lasers, center lasers, left/right lasers, etc.). The base game does have internal lightIDs, but they are subject to change from update to update, so Chroma has it's own mappings that stay consistent between updates. When you are using `lightID` on basic events, this is what you are targetting.

Not only are there base environment light IDs, but the `ILightWithId` component on `Geometry` and `Environment` objects allow you to create new light IDs. They will take the lowest-most available unique integer in the current light ID map. So if you create 100 `Environment` objects all with the ID of "1", it will find the lowest-most available ID in that group that isn't already taken. For practical purposes let's say this ends up being 30. Each following environment statement's ID will then increment as they get assigned and IDs are taken up: `31, 32, 33... etc`.

## Light Events

`LightEvent` is a subclass of `BasicEvent` in ReMapper which includes extra light specific properties/functions. It can be constructed with the object constructor like before or a builder pattern structured like so:

- On `rm.basicEvent`, you can call a function to create a new event based on it's "group" to effect (corresponding to `rm.EventGroup`), along with the following optional parameters: `(beat?: number, value?: number, floatValue?: number)`.
- Then you can call functions on the event that will change the "action" (corresponding to `rm.EventAction`), `on`, `off`, `fade`, `transition`, or `flash`. There are two optional parameters inside, `color` and `lightID`. 
  * For `color`, you can either provide a string literal `Red`, `Blue` or `White` which will use vanilla functionality, or provide a color array `[r,g,b]` or `[r,g,b,a]` which will use Chroma to color the event. 
  * For 'lightID' you can provide a single 'number' or multiple numbers in an array '[]' for the light ID(s) this event will effect.

Here are some examples:
```ts
// Back lasers "red fade" event at beat 2.
rm.basicEvent.backLasers(map, 2).fade('Red')

// Type 3 "on" event at beat 3. Color defaults to blue.
rm.basicEvent.fromType(map, 3).on()

// Left lasers "value 0 (off)" event at beat 0.
rm.basicEvent.leftLasers(map)

// Center lasers "green on" event effecting light ID 100 at beat 0.
rm.basicEvent.centerLasers(map).on([0,1,0], 100)
```

# Light Iterators

Light iterators are designed to run `LightEvent`s through a sequence of "conditions" and "processes". It was initially designed to solve the problem of lighting custom environment lights. The issue being that custom environment lights would create new light IDs that aren't available in the editor. You could get around this by "allocating" existing light IDs and converting them in the script to your custom IDs.

```ts
rm.lightIterator()
    .checkIDs([1, 2, 3])
    .setIDs(4)
    .run(map)
```

* Note: this is equivalent to: 
```ts
// IDs to allow
const checkIDs = [1, 2, 3]

map.lightEvents.forEach((light) => {
    if (light.lightID === undefined) return

    // normalize light IDs to number[] instead of number | number[]
    const lightIDArray = typeof light.lightID === 'number'
        ? [light.lightID]
        : light.lightID

    // check that `lightIDArray` contains any number from `checkIDs`
    const hasAtLeastOneID = lightIDArray.some((x) => checkIDs.some((y) => y === x))
    if (hasAtLeastOneID) {
        light.lightID = 4
    }
})
```

## Conditions/Processes

When the `run` function is called on a light iterator, it will run all of the conditions on every light event in the [active difficulty](https://github.com/Swifter1243/ReMapper/wiki/High-Level-Overview#active-difficulty). Based on whatever lights pass all of the conditions, all of the processes will then be run on each one.

The built-in functions require a bit of explanation. Some functions are designed to work with existing light events incoming from the editor. These functions become unavailable after using `setIDs` because they're no longer relevant.

There are lots of provided conditions and processes but you can also add your own. 
```ts
rm.lightIterator()
    .addCondition(event => {
        return event.beat < 20
    })
    .addProcess(event => {
        event.beat += 1
    })
    .run(map)
```

- The `addCondition` function accepts a function parameter that takes in a light event and returns true or false. It adds this function to it's internal `conditions`.
- The `addProcess` function accepts a function parameter that takes in a light event and returns nothing. It adds this function to it's internal `processes`.

If you want to run the light iterator on light events other than the active difficulty's, you can use the `processEvents` function to pass an array of light events of your choice.

```ts
rm.lightIterator()
    .setIDs(1)
    .processEvents(myEvents)
```

## ID Manipulation

Some of the light ID functions on light iterators are a little confusing at first glance as to what they are trying to achieve. Mainly this is covering the following functions:
- `shiftIDs`
- `normalizeLinear`
- `normalizeWithChanges`
- `remapIDs`

As [talked about above](#Light-Iterators), the purpose of light iterators focus on transferring "allocated" existing IDs to custom IDs. 

***

Let's say you have events on IDs `1, 2, 3`, and you want them to correspond to IDs `1001, 1002, 1003`. In this case this is easy, you can just use the `shiftIDs` function with an `offset` of 1000. 

```ts
rm.lightIterator()
    .shiftIDs(1000)
    .run(map)
```

***

But what happens if you want the same output IDs, but your inputs are `1, 3, 5`? This is where the concept of "normalization" comes in, we want this sequence back to `1, 2, 3` before we shift it. The first thing we can notice is the "step" (difference) between each ID is 2.

![image](https://github.com/user-attachments/assets/8bd953ef-53b9-44ce-8008-9a20f04ac9b4)

For this purpose, we can easily use `normalizeLinear`. It takes in parameters `start` and `step`. Our "start" is 1, since the sequence starts at 1, and our "step" is 2, since there is a difference of 2 between each light ID.

```ts
rm.lightIterator()
    .normalizeLinear(1, 2)
    .shiftIDs(1000)
    .run(map)
```

***

Typically light IDs are simple, with a fixed "step". However, sometimes there are cases where the "step" changes. For example, let's say we have our input IDs in the sequence `1, 2, 4`. This time, our "step" is at 1 at the first number, and then changes to 2 at the second number.

![image](https://github.com/user-attachments/assets/37ba2aa1-529f-4093-85af-2e9ba986aed7)

We will use the `normalizeWithChanges` function in order to transform this into a "normalized" (`1, 2, 3...`) sequence again. It takes in parameters `start` and `map`. The start of our sequence is 1, and the map basically encodes positions in the sequence and what step they have. For example:
```ts
{
   1: 1 // at the first number our step is 1
   2: 2 // at the second number our step is 2
}
```

So in order to fix our sequence, we can write our light iterator like so:
```ts
rm.lightIterator()
    .normalizeWithChanges(1, {
        1: 1,
        2: 2,
    })
    .shiftIDs(1000)
    .run(map)
```

***

Let's say there's not really a pattern in the IDs we want to transfer, maybe the sequence isn't even chronological. For example, we want to change the sequence `3, 9, 5, 6` into the sequence `1000, 1001, 1002, 1003`. We can see a direct correlation from one ID to another:
```
3 --> 1000
9 --> 1001
5 --> 1002
6 --> 1003
```

In order to achieve this, we can use the `remapIDs` function. It takes a dictionary that maps input IDs to output IDs, similarly to what was shown above:
```ts
rm.lightIterator()
    .remapIDs({
        3: 1000,
        9: 1001,
        5: 1002,
        6: 1003
    })
    .run(map)
```

# V3 Events

All of the builder functions for v3 events in ReMapper are stored under a `v3Event` namespace for organization purposes:

![image](https://github.com/user-attachments/assets/ebe945b2-2b3e-47e9-95ff-edad9027bb7a)

All events for V3 lighting are available. To learn more about V3 lighting, see: https://bsmg.wiki/mapping/basic-lighting.html#group-lighting-system-v3