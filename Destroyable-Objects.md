# Prerequisites

- Learn about the [vivify basics](Vivify-Basics) before continuing.

# How Destroyable Objects Work

Certain events (such as [InstantiatePrefab](https://github.com/Aeroluna/Vivify?tab=readme-ov-file#instantiateprefab), [CreateCamera](https://github.com/Aeroluna/Vivify?tab=readme-ov-file#createcamera), and [CreateScreenTexture](https://github.com/Aeroluna/Vivify?tab=readme-ov-file#createscreentexture)) represent an object that is created with an `id` and then can later be destroyed.

ReMapper's implementation of these events recognize this, and provide a `destroyObject` function to do so automatically.

```ts
const prefab = rm.instantiatePrefab(map, {
    beat: 3,
    asset: 'assets/myprefab.prefab',
    id: 'myPrefab1'
})

prefab.destroyObject({
    beat: 6
})
```

It creates a [DestroyObject](https://github.com/Aeroluna/Vivify?tab=readme-ov-file#destroyobject) event that uses the same `id` as the event it was created from.

---

You can also call the function with just a `beat` to destroy the object at.

```ts
prefab.destroyObject(6)
```