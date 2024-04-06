# How it works

ReMapper is based around an input/output difficulty system.

Essentially the idea is, you will have an input difficulty, let's say `ExpertPlusNoArrows.dat`, that you will do mapping/lighting in your editor of choice. Players will not be playing on this difficulty, but don't worry, we'll deal with that later with `exportZip`.

Your script will then import this difficulty and modify it. After you're done, the `Difficulty.save` function will save the result to your output difficulty. Let's say, `ExpertPlusStandard.dat`. 

```ts
const map = await rm.readDifficultyV3("ExpertPlusNoArrows", "ExpertPlusStandard");

map.allNotes.forEach(note => {
    note.beat += 1 // add 1 to each note's beat
})

map.save();
```

The advantage of this approach is that you get a clean slate for your effects every time you run your script. If we for example loaded the same difficulty up again over and over, our effects would stack.

# Good things to know

- ReMapper does not manage requirements/suggestions! If you need a feature from a specific mod, please manage it like so:
```ts
map.require("Noodle Extensions")

// OR

map.require("Noodle Extensions", false) // to remove Noodle Extensions requirement, we specify an optional parameter for whether it will be required or not.

```
This example works verbatim for the `Difficulty.suggest` function.

- ReMapper `4.0.0` and up will load beatmap V2 and beatmap V3. By default the example provided excepts beatmap V3. To load any beatmap version, use the `rm.readDifficulty` function instead. Though it doesn't hurt to be explicit!

```ts
const map = await rm.readDifficulty("<input>", "<output>")
```

- When a `Difficulty` is created, it sets ReMapper's internal `activeDifficulty` to itself. This essentially sets the context of your workspace to that difficulty. If you are trying to work with multiple difficulties at once, it is something to be aware of! Most functions that interact with the difficulty will work with whatever is considered "active".

```ts
rm.note().push() // this pushes to the `notes` array of `activeDifficulty`
```

- Want to automatically zip your map for playtests or uploading? The `exportZip` function has your back!

```ts
rm.exportZip(['ExpertPlusNoArrows']) // We can pass an array of difficulties to exclude from the zip, like our input difficulty!
```

- Do you have visuals elements in one map you want to quickly transfer to others? You can use `transferVisuals!`

```ts
rm.transferVisuals(['ExpertStandard', 'HardStandard']) // array of other difficulties to transfer effects to
```

This will transfer custom events, environment, uninteractable walls, and much more from the active difficulty to the other difficulties! It will also delete all of those existing things in those difficulties so they don't stack up.

If you want to do common notemods across all of the difficulties, there is also a callback to the difficulties being loaded so you can do something like so:

```ts
function doNotemods(difficulty: rm.AbstractDifficulty) {
    difficulty.allNotes.forEach(note => {
        note.beat += 1 // add 1 to each note's beat
    })
}

doNotemods(rm.getActiveDifficulty()) // run notemods on active difficulty
rm.transferVisuals(['ExpertStandard', 'HardStandard'], doNotemods) // also run it on other difficulties
```

BEWARE WITH THIS APPROACH! Changes will persist on the other difficulties across loading the script, since there's no input/output equivalent for them! If you are really going to mutate notes or other objects like this, have a way to reset them!

- workspace

- async