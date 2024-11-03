# Prerequisites

- Read about [beatmap objects](Beatmap-Objects) first.
- You should know about how V3 events work before jumping into this: https://bsmg.wiki/mapping/basic-lighting.html#group-lighting-system-v3

# Property Translations

[What is this?](Property-Translations)

`BPMEvent`

| Raw JSON | ReMapper          |
|----------|-------------------|
| `m`, `f` | `beatsPerMinute`  |
| `p`      | `beatsPerBar`     |
| `o`      | `metronomeOffset` |

`BoostEvent`

| Raw JSON | ReMapper |
|----------|----------|
| `i`      | `boost`  |

`RotationEvent`

| Raw JSON                        | ReMapper   |
|---------------------------------|------------|
| `e`, `et`                       | `early`    |
| `r`, `i`, `customData.rotation` | `rotation` |


<br>
<details>
<summary>Light Events</summary>

`LightColorEvent`

| Raw JSON | ReMapper            |
|----------|---------------------|
| `i`      | `transitionType`    |
| `c`      | `color`             |
| `s`      | `brightness`        |
| `f`      | `blinkingFrequency` |

`LightRotationEvent`

| Raw JSON | ReMapper            |
|----------|---------------------|
| `e`      | `easing`            |
| `l`      | `loopCount`         |
| `r`      | `rotationDegrees`   |
| `o`      | `rotationDirection` |

`LightTranslationEvent`

| Raw JSON | ReMapper    |
|----------|-------------|
| `e`      | `easing`    |
| `t`      | `magnitude` |

</details><br>

<details>
<summary>Light Event Boxes</summary>

`LightColorEventBox`

| Raw JSON | ReMapper                      |
|----------|-------------------------------|
| `f`      | `filter`                      |
| `w`      | `beatDistribution`            |
| `d`      | `beatDistributionType`        |
| `r`      | `brightnessDistribution`      |
| `b`      | `brightnessDistributionFirst` |
| `t`      | `brightnessDistributionType`  |
| `i`      | `distributionEasing`          |
| `e`      | `events`                      |

`LightRotationEventBox`

| Raw JSON | ReMapper                    |
|----------|-----------------------------|
| `f`      | `filter`                    |
| `w`      | `beatDistribution`          |
| `d`      | `beatDistributionType`      |
| `i`      | `distributionEasing`        |
| `r`      | `flipRotation`              |
| `a`      | `rotationAxis`              |
| `s`      | `rotationDistribution`      |
| `b`      | `rotationDistributionFirst` |
| `t`      | `rotationDistributionType`  |
| `l`      | `events`                    |

`LightTranslationEventBox`

| Raw JSON | ReMapper                       |
|----------|--------------------------------|
| `f`      | `filter`                       |
| `w`      | `beatDistribution`             |
| `d`      | `beatDistributionType`         |
| `i`      | `distributionEasing`           |
| `r`      | `flipTranslation`              |
| `a`      | `translationAxis`              |
| `s`      | `translationDistribution`      |
| `b`      | `translationDistributionFirst` |
| `t`      | `translationDistributionType`  |
| `l`      | `events`                       |

</details><br>

<details>
<summary>Light Event Box Groups</summary>

| Raw JSON | ReMapper  |
|----------|-----------|
| `g`      | `groupID` |
| `e`      | `boxes`   |

</details><br>

# V3 Events

All of the builder functions for v3 events in ReMapper are stored under a `v3Event` namespace for organization purposes:

![image](https://github.com/user-attachments/assets/ebe945b2-2b3e-47e9-95ff-edad9027bb7a)

All events for V3 lighting are available. To learn more about V3 lighting, see: https://bsmg.wiki/mapping/basic-lighting.html#group-lighting-system-v3