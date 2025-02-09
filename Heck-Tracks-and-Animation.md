# Prerequisites

- Read about [gameplay objects](Gameplay-Objects) first.
- Read about [custom events](Custom-Events) first.
- This guide builds upon Heck's animation schema, which you should read first. https://github.com/Aeroluna/Heck/wiki/Animation

# Events

All animation events from Heck are implemented, but with the animated properties extracted to an `animation` object. Here's an example of AnimateTrack:
```ts
rm.animateTrack(map, {
    beat: 3,
    duration: 2,
    track: 'myTrack',
    animation: {
        color: [
            [0, 0, 0, 0, 1],
            [1, 1, 1, 0, 1],
        ],
    },
})
```

# Individual Path Animation

Every gameplay object has an `animation` property which lets you animate it's properties throughout it's lifetime.
```ts
rm.colorNote(map, {
    animation: {
       offsetPosition: [
          [0, 10, 0, 0],
          [0, 0, 0, 0.5]
       ] // starts the note 10 units up and then moves it down by the time it's hit (t = 0.5)
    }
})
```

For existing objects (e.g. when you're [iterating notes](Basic-Notemods#running-code-on-each-note)), you can change the `animation` property.
```ts
note.animation.offsetPosition = [
    [0, 10, 0, 0],
    [0, 0, 0, 0.5]
]
```

# Point Definitions

`rm.Difficulty` contains a `pointDefinitions` property which is a dictionary of strings and arbitrary point data. It can be used to shortcut point data:
```ts
map.pointDefinitions['Blue To Red'] = [
    [0, 0, 1, 0, 0],
    [1, 0, 0, 0, 1],
]

rm.colorNote(map, {
    animation: {
        color: 'Blue To Red',
    },
})
```

# Tracks

Did you know Heck's track system supports more than one track? It can be in the form of either a string or an array of strings.

```ts
track: 'track1'
```
```ts
track: ['track1', 'track2', 'track3', ...]
```
The issue with this approach is that it makes it difficult to add or remove tracks. You need to handle the cases where the object may have: 
- No tracks.
- One track in the form of a string.
- Multiple tracks in the form of an array.

Instead, every gameplay object in ReMapper has the `rm.Track` class as the `track` property. It has the goal of simplifying these cases and has the following members:
- `add(value: rm.TrackValue)` Takes in a string or array of strings and adds them to the class.
- `delete(value: rm.TrackValue)` Takes in a string or array of strings and removes existing tracks that match from the class.
- `array()` Returns all of the tracks as an array no matter what. If there are no tracks, an empty array is returned.
- `has(value: rm.TrackValue)` Takes in a string or array of strings and checks if they exist in the class.
- `some(condition: (track: string) => boolean)` Takes in a callback to run on each track and returns true if one of the tracks in the class cause the callback to return true.
- `value` The raw value of the track. It could be undefined, a string, or an array of strings.

Example usage could be like so:
```ts
// safely adds a new track to every note between beat 20 and 0
rm.allNotesBetween(0, 20, (note) => {
    note.track.add('introNote')
})
```

Also keep in mind that `rm.Track` does not appear as the type of `track` in the object constructor ([more info](https://github.com/Swifter1243/ReMapper/wiki/Beatmap-Objects#creating)). Instead it is typed with `rm.TrackValue?`.
```ts
rm.colorNote(map, {
    track: 'myTrack', // can be undefined, string, or string[]
})
```


