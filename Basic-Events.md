# Prerequisites

- Read about [beatmap objects](Beatmap-Objects) first.
- You should understand how basic events work before jumping into this: https://bsmg.wiki/mapping/map-format/lightshow.html#basic-events

# Property Translations

[What is this?](Property-Translations)

| Raw JSON           | ReMapper      |
|--------------------|---------------|
| `et`               | `type`        |
| `i`                | `value`       |
| `f`                | `floatValue`  |
| `customData.color` | `chromaColor` |

# Basic Events

"Basic events" refer to what is basically known as "V2 events". They are considered legacy but the current modcharting paradigm still requires them for certain functions such as the `ILightWithId` functionality of [Environment and Geometry](https://github.com/Swifter1243/ReMapper/wiki/Environment-and-Geometry).

All deprecated basic events that have an equivalent V3 event in the actual beatmap (e.g. `BPMEvent`, `BoostEvent`) are converted on load to their [V3 counterpart](V3-Events).

## Creating A Basic Event

All the builder functions for basic events in ReMapper are stored under a `basicEvent` namespace for organization purposes:

![image](https://github.com/user-attachments/assets/e839456f-153f-402b-9f10-58c160c14576)

All basic events can be created either [using the object constructor](Beatmap-Objects#option-1):
```ts
rm.basicEvent.rightLaserSpeed(map, {
    beat: 4,
    speed: 2,
    direction: rm.SpinDirection.CLOCKWISE
})
```

or by using their own special builder function with relevant parameters:
```ts
rm.basicEvent.rightLaserSpeed(map, 4, 2, rm.SpinDirection.CLOCKWISE)
```

there's also an `abstract` builder function which can be used to make any basic event, but it is typically unsafe.
```ts
rm.basicEvent.abstract(map, {
    beat: 4,
    customData: {
        speed: 2,
        direction: rm.SpinDirection.CLOCKWISE
    }
})
```