# Prerequisites

- Learn about [how to load bundles](Loading-Bundles) before proceeding.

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