# How it works

ReMapper is based around an input/output difficulty system handled by the `AbstractDifficulty` class.

Essentially the idea is, you will have an input difficulty file, let's say `ExpertPlusNoArrows.dat`, that you will do mapping/lighting in your editor of choice. Players generally will not be playing on this difficulty. ([see how to exclude difficulties in the export](#automatic-zipping))

`AbstractDifficulty` will then import this difficulty file and modify it. After you're done, the `AbstractDifficulty.save` function will save the result to your output difficulty file. Let's say, `ExpertPlusStandard.dat`. 

```ts
const map = await rm.readDifficultyV3("ExpertPlusNoArrows", "ExpertPlusStandard");

map.allNotes.forEach(note => {
    note.beat += 1 // add 1 to each note's beat
})

map.save();
```
![image](https://github.com/Swifter1243/ReMapper/assets/61858676/1215e79b-2ac4-4978-b566-04012978c66f)

The advantage of this approach is that you get a clean slate for your effects every time you run your script. If we for example loaded the same difficulty up again over and over, our changes would be present from previous runs. This could cause unintended side effects such as the map growing potentially exponentially in size.

# Good things to know

### Managing Suggestions/Requirements
ReMapper does not manage requirements/suggestions! If you need a feature from a specific mod, please manage it like so:
```ts
map.require("Noodle Extensions")

// OR

map.require("Noodle Extensions", false) // to remove Noodle Extensions requirement, we specify an optional parameter for whether it will be required or not.

```
This example works verbatim for the `AbstractDifficulty.suggest` function.

### Beatmap Version
ReMapper `4.0.0` and up will load beatmap V2 and beatmap V3. 

```ts
const map = await rm.readDifficultyV2("<input>", "<output>")
```
```ts
const map = await.rm.readDifficultyV3("<input>", "<output>")
```

To load any beatmap version, use the `rm.readDifficulty` function instead. Though it doesn't hurt to be explicit!

```ts
const map = await rm.readDifficulty("<input>", "<output>")
```

### Active Difficulty
When a `readDifficulty` function is called, it sets ReMapper's internal `activeDifficulty` to the difficulty it creates. This essentially sets the context of your workspace to that difficulty. If you are trying to work with multiple difficulties at once, it is something to be aware of! Most functions that interact with the difficulty will work with whatever is considered "active".

```ts
rm.colorNote().push() // this pushes to the `notes` array of `activeDifficulty`
```

### Automatic Zipping
Want to automatically zip your map for playtests or uploading? The `rm.exportZip` function has your back!

```ts
rm.exportZip(['ExpertPlusNoArrows']) // We can pass an array of difficulties to exclude from the zip, like our input difficulty!
```

### Multi-Difficulty Visuals/Effects
Do you have visual elements in one map you want to quickly transfer to others? You can use `rm.transferVisuals`!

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

doNotemods(map) // run notemods on current difficulty
rm.transferVisuals(['ExpertStandard', 'HardStandard'], doNotemods) // also run it on other difficulties
```

BEWARE WITH THIS APPROACH! Changes will persist on the other difficulties across loading the script, since there's no input/output equivalent for them! If you are really going to mutate notes or other objects like this, have a way to reset them!

### Workspace Directory

Want to script externally (outside of the map directory)? Before any difficulties are loaded, you can set a working directory like so:
```ts
rm.setWorkingDirectory("<path to map folder>")
```

From that point forward, any functions working with the map folder (such as `transferVisuals` or `exportZip`) will be relative to the working directory you set.

### Asynchronous Functions

If any functions return a `Promise`, they are asynchronous. This means your code may not necessarily wait for them to finish before moving on. This is useful for doing things such as sending out a bunch of requests to read/write things in your computer (I/O), and in the meantime running independent code.


```ts
const model = rm.getModel("<some model>") // accessing file, so it's an I/O operation

// do stuff that doesn't rely on "model"

const finishedModel = await model // declare that you're waiting for "model" to finish, store the result
```

* This is **NOT** multithreading! Everything is still a single thread, it's just that read/write requests are not CPU bound, so they can happen simultaneously. JS will simply prioritize what code to process depending on when requests are done.

Why this is important, is that any functions that deal with I/O in ReMapper are going to do so asynchronously. Some examples include `AbstractDifficulty.save`, `ModelScene.static`, `ModelScene.animate`, or even `rm.readDifficulty`.

This usually won't matter, but a good example is if you were trying to access the scene data on a `ModelScene` before the scene has finished, because it's waiting on files to be grabbed. You'd need to tell your code to wait for the scene to finish before it can access anything.

```ts
const staticPromise = scene.static("<model>")
scene.objectInfo // potentially uninitialized

await staticPromise // tell code to wait for scene to finish
scene.objectInfo // guaranteed to be initialized
```

Often functions that are dealing with the active difficulty (such as the ModelScene stuff) will add their process to the active difficulty's internal `awaitingCompletion` field. The `AbstractDifficulty.save` function will automatically await all of those, so you don't need to worry about awaiting difficulty-bound stuff before saving.