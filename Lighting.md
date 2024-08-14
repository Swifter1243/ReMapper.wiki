# Basic Events

## 

"Basic events" refer to what is basically known as "V2 lighting". They are considered legacy but the current modcharting paradigm still requires them for certain functions such as the `ILightWithId` functionality of [Geometry](https://github.com/Swifter1243/ReMapper/wiki/Environment-and-Geometry#geometry). You can find more about them here: https://bsmg.wiki/mapping/map-format/lightshow.html#basic-events

All deprecated basic events that have an equivalent V3 event in the actual beatmap (e.g. `BPMEvent`, `BoostEvent`) are converted on load to their V3 counterpart.

## Creating

All of the constructor functions for basic events in ReMapper are stored under a `basicEvent` namespace for organization purposes:

![image](https://github.com/user-attachments/assets/e839456f-153f-402b-9f10-58c160c14576)

All basic events can be created either [using the object constructor](Beatmap-Objects#creating):
```ts
rm.basicEvent.rightLaserSpeed({
    beat: 4,
    speed: 2,
    direction: rm.SpinDirection.CLOCKWISE
}).push()
```

or by using their own special constructor with relevant parameters:
```ts
rm.basicEvent.rightLaserSpeed(4, 2, rm.SpinDirection.CLOCKWISE)
```

there's also an `abstract` constructor which can be used to make any basic event, but it is typically unsafe.
```ts
rm.basicEvent.abstract({
    beat: 4,
    customData: {
        speed: 2,
        direction: rm.SpinDirection.CLOCKWISE
    }
}).push()
```

## Light Events

`LightEvent` is a subclass of `BasicEvent` in ReMapper which includes extra light specific properties/functions. It can be constructed with the object constructor like before or a builder pattern structured like so:

- It first accepts a constructor for the "group" (corresponding to `rm.EventGroup`) to effect, along with the following optional parameters: `(beat?: number, value?: number, floatValue?: number)`.
- Then it accepts a constructor for the "action" (corresponding to `rm.EventAction`), `on`, `off`, `fade`, `transition`, or `flash`. There are two optional parameters inside, `color` and `lightID`. 
  * For `color`, you can either provide a string literal `Red`, `Blue` or `White` which will use vanilla functionality, or provide a color array `[r,g,b]` or `[r,g,b,a]` which will use Chroma to color the event. 
  * For `lightID` you can provide a `number` or `number[]` for the lightID(s) this event will effect.

Here are some examples:
```ts
// Back lasers "red fade" event at beat 2.
rm.basicEvent.backLasers(2).fade('Red').push()

// Type 3 "on" event at beat 3. Color defaults to blue.
rm.basicEvent.fromType(3).on().push()

// Left lasers "value 0 (off)" event at beat 0.
rm.basicEvent.leftLasers().push()

// Center lasers "green on" event effecting lightID 100 at beat 0.
rm.basicEvent.centerLasers().on([0,1,0], 100).push()
```