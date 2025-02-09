# Prerequisites

- Learn about [how to load bundles](Loading-Bundles) before proceeding.

# Materials

You can access the materials from the bundle using the `materials` property on `bundleInfo`. You might want to set that to a constant.

```ts
const materials = bundle.materials
```

The `materials` property will contain all the materials that are on your bundle.

![img.png](<images/material intellisense.png>)

On any given material, there are a few properties/functions

- `name` - Simply the key of the material in the `materials` object
- `path` - The path of the material in the asset bundle (e.g. `assets/materials/mymaterial.mat`)
- `propertyTypes` - Contains the type of each property on the material, which be like the `type` value in [SetMaterialProperty](https://github.com/Aeroluna/Vivify?tab=readme-ov-file#setmaterialproperty), for example.
- `set` - Allows you to set/animate the properties using a [SetMaterialProperty](https://github.com/Aeroluna/Vivify?tab=readme-ov-file#setmaterialproperty) event.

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

- `blit` - Apply the material as an image effect using the [Blit](https://github.com/Aeroluna/Vivify?tab=readme-ov-file#blit) custom event.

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