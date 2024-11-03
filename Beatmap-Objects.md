# Prerequisites

- Make sure you've read the [overview](Overview.md) before continuing.

# Creating

ReMapper typically comes with 2 functions to create beatmap objects.

For example, let's look at creating a new `ColorNote`. The `rm.colorNote` function will be used to create it, and there's multiple ways we can use it.

### Option #1
First we pass the difficulty, and then we pass an object `{}` with all of the fields we want on the note.

```ts
rm.colorNote(map, {
    beat: 3,
    cutDirection: rm.NoteCut.DOWN
})
```

* TIP: Press `Ctrl + Space` to show all of the fields available in the object:

![image](https://github.com/Swifter1243/ReMapper/assets/61858676/08d15c31-b18d-4594-8653-e2e20473da6f)

* TIP: Hover over a written property to get a description of what it does:

![image](https://github.com/Swifter1243/ReMapper/assets/61858676/04b157cd-9e4b-4876-8b77-2d81739b0896)

### Option #2
We pass the difficulty, and then we provide individual properties that are organized in order of relevance (e.g. beat, color, cut direction...).

```ts
rm.colorNote(map, 3, rm.NoteType.BLUE, rm.NoteCut.DOWN)
```

* TIP: Press `Ctrl + Space` while inside the parenthesis of a function (where the parameters are being written) to display all of the parameters you can write. You can use the arrow keys to switch between the 2 options.

![image](https://github.com/Swifter1243/ReMapper/assets/61858676/aacf87b8-0098-4046-bf0f-18efb29e7023)

# Duplicating

Let's say you have some note on the beatmap you'd like to duplicate. To do this, you can use the `copy` function on it. This will create a copy of the note and push it to the same difficulty automatically.

```ts
const note2 = note1.copy()
```

# Destroying

If you want some object to no longer be on the beatmap anymore, you can call the `destroy` function on it.

```ts
note.destroy()
```

# Fake Objects

All objects that have "fake" arrays (`fakeColorNotes`, `fakeBombNotes`, `fakeObstacles`, etc.) are simply flagged as fake with a "fake" parameter. On save, they're split back into their respective arrays.

If you want to create a fake object, you can simply flag it with `fake: true`.

```ts
rm.colorNote(map, {
    fake: true
})
```

# Life

All gameplay objects (objects that show up physically) have `life`, `lifeStart`, and `lifeEnd` properties.

* `life` is the duration of the object's lifetime in beats. This is calculated based on the note's jump speed, offset, and the song's BPM. If it is set, it will also use these factors.
* `lifeStart` is the beat that the object's lifetime begins. This is not to be confused with `beat`, which is typically halfway through it's lifetime.
* `lifeEnd` is the beat that the object's lifetime ends. 

⚠️ `lifeStart` and `lifeEnd` both set `beat` and are mutually exclusive.

⚠️ `lifeStart` and `lifeEnd` are calculated from `life`, so they should be set after.

```ts
// This object will spawn at beat 1 and stay for 4 beats

rm.colorNote(map, {
    life: 4,
    lifeStart: 1
})
```