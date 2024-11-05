# Prerequisites

- You should learn about how [vivify custom events](Vivify-Custom-Events) work before continuing.
- For animated properties, learn about [heck animations](Heck-Tracks-and-Animation).

# Loading Bundles

The "bundle loading" system uses the `bundleinfo.json` file outputted by [VivifyTemplate](https://github.com/Swifter1243/VivifyTemplate).

You can import the JSON file at compile time using an import statement at the top of your file like so:
```ts
import * as bundleInfo from './bundleinfo.json' with { type: 'json' }
```

The `rm.loadBundle` function will then take in `bundleInfo` and return a typed list of [materials](#materials) and [prefabs](#prefabs) from your bundle.

```ts
const bundle = rm.loadBundle(bundleInfo)
```

---

The second parameter also determines whether to add the bundle CRCs from the `bundleInfo` to the Info.dat. It is true by default.

```ts
const bundle = rm.loadBundle(bundleInfo, false) // false to not update Info.dat CRCs
```

# Materials

You can access the materials from the bundle using the `materials` property. You might want to set that to a constant.

```ts
const materials = bundle.materials
```

The `materials` property will contain all the materials that are on your bundle.

![img.png](<images/material intellisense.png>)

On any given material, there are a few properties/functions

- `name` - Simply the key of the material in the `materials` object
- `path` - The path of the material in the asset bundle (e.g. `assets/materials/mymaterial`)
- `propertyTypes` - Contains the type of each property on the material, which be like the `type` value in [SetMaterialProperty](https://vivify.aeroluna.dev/docs/#setmaterialproperty), for example.
- `set` - Allows you to set/animate the properties using a [SetMaterialProperty](https://vivify.aeroluna.dev/docs/#setmaterialproperty) event.

`(difficulty, properties, beat, duration, easing?)`
```ts
materials.myMaterial.set(
    map,
    {
        _Color: [0,0,0],
        _Brightness: [[0, 0], [1, 1]]
    },
    0,
    10
)
```

- `blit` - Apply the material as an image effect using the [Blit](https://vivify.aeroluna.dev/docs/#blit) custom event.

The event is constructed the same way as other [vivify custom events](Vivify-Custom-Events#events), but the `asset` field is filled out for you.

`(difficulty, time, duration, properties?, easing?)`
```ts
materials.mymaterial.blit(map, 0, 3)
```
OR
```ts
materials.mymaterial.blit(map, {
    beat: 0,
    duration: 3
})
```

- `defaults` - Contains all the values that the material has in the inspector in Unity for each property.

![img.png](<images/material defaults.png>)

```ts
materials.customsabertrail.defaults._Color // [1, 0, 0.0431814, 1]
```

![img.png](<images/material inspector color.png>)

# Prefabs