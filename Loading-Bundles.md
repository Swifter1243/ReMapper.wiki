# Prerequisites

- You should learn about how [vivify custom events](Vivify-Basics#events) work before continuing.
- For animated properties, learn about [heck animations](Heck-Tracks-and-Animation).

# Loading Bundles

The "bundle loading" system uses the `bundleinfo.json` file outputted by [VivifyTemplate](https://github.com/Swifter1243/VivifyTemplate).

You can import the JSON file at compile time using an import statement at the top of your `script.ts` file like so:
```ts
import * as bundleInfo from './bundleinfo.json' with { type: 'json' }
```

The `rm.loadBundle` function will then take in `bundleInfo` and return a typed list of [materials](#materials) and [prefabs](#prefabs) from your bundle.

```ts
const bundle = rm.loadBundle(bundleInfo)
```

**It will also update the [info file bundle checksums](Vivify-Basics#info-file-bundle-checksums) automatically.** If you want to disable this behavior, the second parameter in the `rm.loadBundle` determines whether this will happen.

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
- `path` - The path of the material in the asset bundle (e.g. `assets/materials/mymaterial.mat`)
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

The event is constructed the same way as other [vivify custom events](Vivify-Basics#events), but the `asset` field is filled out for you.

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

You can access the prefabs from the bundle using the `prefabs` property. You might want to set that to a constant.

```ts
const prefabs = bundle.prefabs
```

The `prefabs` property will contain all the prefabs that are on your bundle.

![img.png](<images/prefab intellisense.png>)

On any given prefab, there are a few properties/functions
- `name` - Simply the key of the prefab in the `prefabs` object
- `path` - The path of the material in the asset bundle (e.g. `assets/materials/myprefab.prefab`)
- `instantiate` - Allows you to create a [prefab instance](#prefab-instances) of this prefab.

`(difficulty, beat = 0)`
```ts
prefabs.myprefab.instantiate(map, 3)
```

You can also use an object `{}` to specify the id of the prefab instance and other properties.

```ts
prefabs.myprefab.instantiate(map, {
    beat: 0,
    id: 'myID'
})
```

# Prefab Instances

A prefab instance is an abstraction of the prefab system in Vivify and wraps around an [InstantiatePrefab](https://vivify.aeroluna.dev/docs/#instantiateprefab) event.

```ts
// holds a reference to a prefab instance
const myPrefabInstance = prefabs.myprefab.instantiate(map, 0)
```

There's a number of properties/functions on a `PrefabInstance`.

- `event` - A reference to the `InstantiatePrefab` event which created this prefab.
- `destroyed` - Whether the `destroy` function has been called on this instance yet.
- `destroy` - Creates a `DestroyPrefab` event for this instance at a desired beat.

```ts
const myPrefabInstance = prefabs.myprefab.instantiate(map, 0)

myPrefabInstance.destroy(3)
```

The following get/set the properties from the associated `InstantiatePrefab` event.
- `id`
- `track`
- `localPosition`
- `localRotation`
- `position`
- `rotation`
- `scale`

# Assigning Objects With Prefabs

When using [AssignObjectPrefab](https://vivify.aeroluna.dev/docs/#assignobjectprefab) events, it is best to use the `path` property on prefabs you want to use instead of finding it manually.

```ts
rm.assignObjectPrefab(map, {
    colorNotes: {
        track: 'myColorNotes',
        asset: prefabs.mycolornote.path
    }
})
```

This will ensure if the path of the prefab changes, your script will automatically accommodate.