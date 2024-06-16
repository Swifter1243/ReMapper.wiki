# Creating

ReMapper comes with functions to construct beatmap objects that echo the parameters of the class constructor, as well as an optional "shortcut" version.

For example, let's look at a `ColorNote`. We can either use the overload which echoes the `ColorNote` constructor, which is just an object literal that will initialize the object's fields:

```ts
rm.colorNote({
    beat: 3,
    cutDirection: rm.NoteCut.DOWN
})
```

* TIP: Press `Ctrl + Space` to show all of the fields available in the object:

![image](https://github.com/Swifter1243/ReMapper/assets/61858676/08d15c31-b18d-4594-8653-e2e20473da6f)

* TIP: Hover over a written property to get a description of what it does:

![image](https://github.com/Swifter1243/ReMapper/assets/61858676/04b157cd-9e4b-4876-8b77-2d81739b0896)

OR we can use the "shortcut" version which lets you set fields in the note, in order of relevance:

```ts
rm.colorNote(3, rm.NoteType.BLUE, rm.NoteCut.DOWN)
```

* TIP: Press `Ctrl + Space` while inside the parenthesis of a function (where the parameters are being written) to display all of the parameters of the current overload. Use arrow keys to navigate different overloads.

![image](https://github.com/Swifter1243/ReMapper/assets/61858676/aacf87b8-0098-4046-bf0f-18efb29e7023)

***

Note: These functions only create the object, but do not push them to the difficulty on their own.

# Pushing

Every beatmap object has a `push` function that automatically pushes to the relevant array in the [active difficulty](https://github.com/Swifter1243/ReMapper/wiki/High-Level-Overview#active-difficulty).

```ts
note({
   beat: 3
}).push()
```

This function includes a `clone` parameter which determines whether the pushed object will be a copy, by default it is true.

```ts
const n = rm.colorNote({
   beat: 3
})
n.push() OR n.push(true) // push a copy
n.beat = 4 // does not effect pushed note
```

```ts
const n2 = rm.colorNote({
   beat: 3
})
n2.push(false) // push
n2.beat = 4 // mutates (changes) pushed note
```

# Life/Life Start

All beatmap objects have `life` and `lifeStart` properties. They are essentially the object equivalent of custom event's `duration` and `beat`.

* `life` is the definite duration of the object's lifetime in beats. This is calculated based on the note's jump speed, offset, and the song's BPM. If it is set, it will also use these factors to calculate either the duration or offset such that the lifetime matches what you want.
* `lifeStart` is the definite beat that the object's lifetime begins. If it is set, it will calculate the object's new `beat` such that it lines up with what is set. This calculation is based on `life`, so it's important to set that first.