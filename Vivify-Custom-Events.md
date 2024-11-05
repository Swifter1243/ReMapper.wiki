# Prerequisites

- Read about [custom events](Custom-Events) first.
- Read about how Vivify's events work: https://vivify.aeroluna.dev/docs/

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