# Prerequisites

- Read about [beatmap objects](Beatmap-Objects) first.
- Look at how custom events are structured first: https://github.com/Aeroluna/CustomJSONData?tab=readme-ov-file#custom-events

# Property Translations

[What is this?](Property-Translations)

| Raw JSON | ReMapper     |
|----------|--------------|
| `d`      | `unsafeData` |
| `t`      | `type`       |

# Location

Custom events are stored on the difficulty under the `customEvents` object.

```
difficulty
└── customEvents
    ├── animateTrackEvents
    ├── assignPathAnimationEvents
    └── ...
```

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

When trying to convert events from the Noodle/Chroma/Vivify documentation into ReMapper, you can follow this format:

![image](https://github.com/user-attachments/assets/da363cc3-bc84-4971-a9b0-68951dfde520)

- The 'beat' property is included in the object `{}`
- The 'type' property is __NOT__ included in the object `{}` you pass because it's already given by the function call (e.g. `assignPlayerToTrack`).
- Additional properties are included in the root object `{}`, no need for an extra `d` object.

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

# Unsafe Data

Just like how beatmap objects have their [`customData` properties extracted on load](Beatmap-Objects#unsafe-custom-data), custom events have their `d` (data) extracted on load.

On load, all the properties that will be directly on the class are taken off of the `d` object. The remaining `d` object is given to the class as `unsafeData`.

```ts
// This is a simplified example of what happens on load

const inputJson = {
    d: {
        duration: 3
    }
}

event.duration = inputJson.d.duration
delete inputJson.d.duration

event.unsafeData = inputJson.d
```

On save, all the `d` related properties (such as `duration`) are recombined with `unsafeData`.

```ts
// This is a simplified example of what happens on save

const outputJson = {
    d: {
        duration: event.duration,
        ...event.unsafeData
    }
}
```