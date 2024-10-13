# Creating

ReMapper typically comes with 2 functions to create beatmap objects.

For example, let's look at creating a new `ColorNote`. The `rm.colorNote` function will be used to create it, and there's multiple ways we can use it.

### Option #1
First we pass the difficulty, and then was pass an object `{}` with all of the fields we want on the note.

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

# Life/Life Start

All beatmap objects have `life` and `lifeStart` properties. They are essentially the object equivalent of custom event's `duration` and `beat`.

* `life` is the definite duration of the object's lifetime in beats. This is calculated based on the note's jump speed, offset, and the song's BPM. If it is set, it will also use these factors to calculate the offset such that the lifetime matches what you want.
* `lifeStart` is the definite beat that the object's lifetime begins. If it is set, it will calculate the object's new `beat` such that it lines up with what is set. This calculation is based on `life`, so it's important to set that first.