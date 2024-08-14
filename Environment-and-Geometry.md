## If you intend on hopping straight into models, head to the [Model Scene](Model-Scene) page.

# Creating

If you are confused on what Environment statements are, see: https://github.com/Aeroluna/Heck/wiki/Environment

While Heck uses a single array for environment and geometry objects, ReMapper splits them into separate `Environment` and `Geometry` arrays. They are accessible on an `AbstractDifficulty`'s `environment` and `geometry` arrays, along with `rawEnvironment` which builds a union array of both. 

* Note: pushing to the union array will not reflect the respective arrays in the difficulty!

## Environment

You can create an environment statement [just like you would expect](Beatmap-Objects#creating):

```ts
rm.environment({
    id: 'Sun',
    lookupMethod: 'Contains', // lookupMethod is "Contains" by default
    position: [0, 0, 0]
}).push()
```

## Geometry

A geometry statement is also created similarly:
```ts
rm.geometry({
    type: 'Cube',
    material: {
        shader: 'Standard'
    }
}).push()
```

If you are using the same `material` for multiple objects, it is a good idea to make materials part of the difficulty and then reference them. This allows them to all be rendered in one draw call, which is important for performance.

```ts
map.geometryMaterials['myMaterial'] = {
    shader: 'Standard'
}

rm.geometry({
    type: 'Cube', // type is 'Cube' by default
    material: 'myMaterial'
}).push()
```

***

On both `Environment` and `Geometry`, `lightID` and `lightType` will initialize the corresponding properties in the `ILightWithId` component:

```ts
rm.geometry({
   lightID: 3,
   lightType: rm.EventGroup.BACK_LASERS
}).push()

// equivalent to:

rm.geometry({
    components: {
        ILightWithId: {
            lightID: 3,
            type: rm.EventGroup.BACK_LASERS
        }
    }
}).push()
```

# Regex

When trying to use the `Regex` lookup method on `Environment`, there are a lot of patterns that can be noticed:

![image](https://github.com/Swifter1243/ReMapper/assets/61858676/1d983175-9645-4f10-8129-84fbdd5434c3)

To try to capitalize on these patterns, the `Regex` class can be used to construct an id by chaining functions.
```ts
rm.environment({
    id: rm.regex('LightRailingSegment').vary(2).separate(1).add('NeonTubeDirectionalL').end()
}).push()
```

This statement targets `LightRailingSegment (2).[1]NeonTubeDirectionalL`, and evaluates to:
```
LightRailingSegment \(2\)\.\[1\]NeonTubeDirectionalL$
```

***

The `rm.regex()` function creates an `rm.Regex` class. It has an optional parameter to initialize the string. `rm.Regex` contains the following members:
- `string` the internal string.
- `add(string: string)` appends to the internal string.
- `end()` returns the final string with `$` appended, which signifies the end of the line in regex.
- `start()` specifies the start of the string with the end of a previous separator: `"]"`.
- `separate(index?: number)` handles the `.[x]` part of IDs (e.g. `Object.[0]Object`).
   * If `index` is undefined, it will resolve to `\.\[\d*\]` which accepts any number. 
   * If `index` is defined, it will resolve to `\.\[<index>\]`, as a definite index.
- `vary(number?: number)` handles the ` (x)` part of IDs (e.g. `Object (1)`).
   * if `number` is undefined, it will resolve to `(|\s\(\d*\))` which accepts any number (`Object (x)`, or no variation at all (`Object`).
   * if `number` is defined, it will resolve to ` \(<number>\)` as a definite variation. If `number` is zero, no variation at all.
- `verify()` checks if the statement is a valid regex statement, or if it has syntax errors.

# Removal

If you want to clear out a bunch of objects at the start of the map to make way for what you'll be doing, you can use the `rm.environmentRemoval()` function to list a bunch of them out.

It will take an array of strings, as well as a lookup method to construct `Environment` objects with. These objects are automatically pushed to the [active difficulty](https://github.com/Swifter1243/ReMapper/wiki/High-Level-Overview#active-difficulty). Their position will be set really far away, which virtually removes them from the scene.

```ts
// Lookup method not provided, defaults to `Contains`
rm.environmentRemoval([
    'Clouds',
    'Mountains',
    'WaterRainRipples',
    'Smoke',
    'Rail',
])

// or 

rm.environmentRemoval([
    'Clouds',
    'Mountains',
    'WaterRainRipples',
    'Smoke',
    'Rail',
], 'Contains')
```

# Base Environment

The "base environment" refers to the root object in the environment hierarchy.
![image](https://github.com/Swifter1243/ReMapper/assets/61858676/c34286f4-f04c-464d-805f-94dfa8ed92f0)

There should only ever be one statement in the entire map for this object, so `rm.getBaseEnvironment` returns an `rm.Environment` instance that targets the object which is gauranteed to already be in the active difficulty's `environment` array.

An additional `rm.setBaseEnvironmentTrack` helper function exists that is used by the [fog system](Fog).