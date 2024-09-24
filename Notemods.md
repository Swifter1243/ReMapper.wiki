## Prerequisite

Make sure you've read about Heck's [object properties](https://github.com/Aeroluna/Heck/wiki/Objects) as well as [animation properties](https://github.com/Aeroluna/Heck/wiki/AnimationProperties) to understand how to manipulate notes.

# Running Code On Each Note

An `AbstractDifficulty` has arrays for all of the notes types; `notes`, `bombs`, `arcs`, and `chains`. It also has an `allNotes` union array which combines all of these. 

* Note: pushing to the union array will not reflect the respective arrays in the difficulty!

An example of iterating every note in the difficulty and, adding a track to them for example, is as follows:

```ts
map.allNotes.forEach(note => {
    note.track.add('someTrack')
})
```

* Note: `map` is assumed to be your `AbstractDifficulty`

## Specifying Note Subtypes

Whatever array you're iterating will only give you access to the properties that all of the notes in the array have. If you try to iterate the `allNotes` array intending to edit `disableSpawnEffect` for example, you'll get an error:

![image](https://github.com/user-attachments/assets/0274eea8-966d-4196-bef8-94293f1fa59f)

As you can see in the screenshot above, your editor will tell you why the error has occured. The error above is that `Arc` does not have the `disableSpawnEffect` property, so TypeScript won't let you modify it in case you happen to iterate an `Arc`.

In order to get around this, you need to tell TypeScript that at runtime you are only going to change `disableSpawnEffect` on the notes that have it. You can do this with a simple if statement, and it should recognize that you have access to that property inside of the if statement.

![image](https://github.com/user-attachments/assets/ec5bfbd8-0f30-4688-8377-b4d01bbf1a7c)

## Duplicating Notes

If you're iterating notes and want to "copy" the note, you can use the `push` method which will create a copy, push it to the notes array, and give you a reference to it.

```ts
map.allNotes.forEach(note => {
    note.color = [1,0,0]

    const note2 = note.push()
    note2.color = [0,1,0] // doesn't effect "note"
})
```

## Notes Between

An easy way to iterate notes in a given area of a song is to use the various "notesBetween" functions. Functions for all individual types exist as well as all notes:
- `rm.colorNotesBetween`
- `rm.bombsBetween`
- `rm.arcsBetween`
- `rm.chainsBetween`
- `rm.allNotesBetween`

The first argument is the minimum beat (inclusive), and the second argument is the maximum beat (exclusive). Here's an example of iterating the first 20 beats of a song:

```ts
rm.allNotesBetween(0, 20, note => {
    // code here
})
```

* Note: This is equivalent to:
```ts
map.allNotes.forEach(note => {
    if (note.beat >= 0 && note.beat < 20) {
        // code here
    }
})
```

# Fake Notes

As of beatmap V3, fake notes were separated into their own array in the `customData` property of the difficulty. This creates an issue because this is not the case on beatmap V2. So, to simplify matters, the `fake` property on ReMapper's notes will either export with the property in V2, or split the array on save in V3.

```ts
rm.colorNote({
    fake: true,
    track: 'myFakeNote'
}).push()
```

* V3:

![image](https://github.com/Swifter1243/ReMapper/assets/61858676/24185ba9-99f5-42a8-a36f-3d3cc571822a)

* V2:

![image](https://github.com/Swifter1243/ReMapper/assets/61858676/fd036893-eeee-4b3e-b4cd-fa418a4e89cd)

# Note Iterators

Note iterators are designed to run notes through a sequence of "conditions" and "processes" in order to modularly create notemod effects that would normally have to be written with a verbose for loop.

```ts
rm.noteIterator()
    .betweenTime(0, 20)
    .betweenXPositions(0, 2)
    .addTrack('myNote')
    .run()
```

* Note: this is equivalent to: 
```ts
map.allNotes.forEach(note => {
    const inTime = note.beat >= 0 && note.beat < 20
    const inPosition = note.x >= 0 && note.x < 2
    
    if (inTime && inPosition) {
        note.track.add('myNote')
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

If you want to run the note iterator on notes other than the active difficulty's, you can use the `processNotes` function to pass an array of notes of your choice.
```ts
rm.noteIterator()
    .addTrack('myNotesTrack')
    .processNotes(myNotes)
```

## Note Type Filtering

Note iterator are generic and extend all note types by default. If you wish to only filter a certain type of notes, you can use the `onlyArcs`, `onlyBombs`, `onlyChains`, `onlyColorNotes`, and `setTypeFilter` functions.

```ts
rm.noteIterator()
    .onlyArcs()
    .addTrack('myArc')
    .run()
```

The code snippet above will allow only arcs to pass. But on top of that, it also types the entire class so that all conditions and processes use the correct type based on the filter.

![image](https://github.com/user-attachments/assets/8fb5534e-9b4e-4bd6-9d4a-c07e8c7d1e61)

If you wish to filter more than one type of note, the `setTypeFilter` function will allow you to pass an array of strings to represent each note type you want.

```ts
rm.noteIterator()
    .setTypeFilter(['Arc', 'Bomb'])
    .run() // only runs on Arcs and Bombs.
```