# Prerequisites

- Read about [beatmap objects](Beatmap-Objects) first.

# Property Translations

[What is this?](Property-Translations)

| Raw JSON | ReMapper     |
|----------|--------------|
| `d`      | `unsafeData` |
| `t`      | `type`       |

# Creating

You have 3 options for creating custom events.

### Option 1

You can use the [object constructor](Beatmap-Objects#option-1) to create a custom event.

```ts
rm.animateTrack(map, {
    beat: 2,
    duration: 4,
    track: 'myTrack',
    animation: {
        dissolve: [[0, 0], [1, 1]]
    }
})
```

The 'type' property is excluded in the object `{}` you pass because it's already given by the function call (e.g. `animateTrack`)

### Option 2

You can [pass parameters in order of relevance](Beatmap-Objects#option-2) to create a custom event.

```ts
rm.animateTrack(map, 2, 'myTrack', 4, {
    dissolve: [[0, 0], [1, 1]]
})
```

### Option 3

You can create an "abstract" custom event which is mostly untyped and not preferred if the event already exists in ReMapper.

```ts
rm.abstractCustomEvent(map, {
    beat: 2,
    type: 'AnimateTrack',
    unsafeData: {
        duration: 4,
        dissolve: [[0, 0], [1, 1]]
    }
})
```

---

You also have the option to create the abstract event in order of relevant parameters (`beat`, `type`, `data`).

```ts
rm.abstractCustomEvent(map, 2, 'AnimateTrack', {
    duration: 4,
    dissolve: [[0, 0], [1, 1]]
})
```