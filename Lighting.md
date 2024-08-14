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

# Light Iterators

Light iterators are designed to run `LightEvent`s through a sequence of "conditions" and "processes". It was initially designed to solve the problem of lighting custom environment lights. The issue being that custom environment lights would create new lightIDs that aren't available in the editor. You could get around this by "allocating" existing lightIDs to equivalent custom lightIDs and converting them in the script.

```ts
rm.lightIterator()
    .hasIDs([1, 2, 3])
    .setIDs(4)
    .run()
```

* Note: this is equivalent to: 
```ts
// IDs to allow
const hasIDs = [1, 2, 3]

map.lightEvents.forEach((light) => {
    if (light.lightID === undefined) return

    // normalize lightIDs to number[] instead of number | number[]
    const lightIDArray = typeof light.lightID === 'number'
        ? [light.lightID]
        : light.lightID

    // check that `lightIDArray` contains any number from `hasIDs`
    const hasAtLeastOneID = lightIDArray.some((x) => hasIDs.some((y) => y === x))
    if (hasAtLeastOneID) {
        light.lightID = 4
    }
})
```

## Conditions/Processes

When the `run` function is called on a note iterator, it will run all of the conditions on every note in the [active difficulty](https://github.com/Swifter1243/ReMapper/wiki/High-Level-Overview#active-difficulty). Based on whatever notes pass all of the conditions, all of the processes will then be run on each one.

There are lots of provided conditions (example: `betweenTime`) and processes (example: `addTrack`) but you can also add your own.

```ts
rm.noteIterator()
    .addCondition(note => {
        return note.beat < 20
    })
    .addProcess(note => {
        note.beat += 1
    })
    .run()
```

- The `addCondition` function accepts a function parameter that takes in a note and returns true or false. It adds this function to it's internal `conditions`.
- The `addProcess` function accepts a function parameter that takes in a note and returns nothing. It adds this function to it's internal `processes`.

If you want to run the note iterator on notes other than the active difficulty's, you can use the `processNotes` track to pass an array of notes of your choice.
```ts
rm.noteIterator()
    .addTrack('myNotesTrack')
    .processNotes(myNotes)
```