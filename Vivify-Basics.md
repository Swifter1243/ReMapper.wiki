# Prerequisites

- Read about [custom events](Custom-Events) first.
- Read about how Vivify's events work: https://github.com/Aeroluna/Vivify?tab=readme-ov-file#event-types
- Learn about how ReMapper handles the [Info file](Info) first.

# Events

In terms of using Vivify with the beatmap, it's almost entirely event based.

All events from Vivify are implemented. Here's an example of InstantiatePrefab:
```ts
rm.instantiatePrefab(map, {
    beat: 3,
    asset: 'assets/myprefab.prefab',
    id: 'myPrefab1'
})
```

* Tip: For `InstantiatePrefab` and similar "creation" events, see [destroyable objects](Destroyable-Objects).

All Vivify events from the documentation follow the same format, with all the properties being on the class. ([see how to create beatmap objects and check their properties](Beatmap-Objects#Creating))

# Info File Bundle Checksums

When setting up the project with asset bundles, (see: https://github.com/Aeroluna/Vivify?tab=readme-ov-file#creating-an-asset-bundle) you'll need to add the bundle checksums to the `Info.dat` file.

You're able to set this manually using the `assetBundleChecksums` property on the Info.dat:

```ts
info.assetBundleChecksums = {
    '_windows2019': 1414251160,
    '_windows2021': 6436275894,
    '_android2021': 4262884586,
}
```

But it is **highly** recommended to use the [bundle loading system](Loading-Bundles) instead, which adds the checksum automatically.