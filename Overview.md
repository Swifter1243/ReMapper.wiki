# Prerequisites

- You should make yourself familiar with [how beatmap projects are structured](https://bsmg.wiki/mapping/map-format.html) before continuing, such that you understand the following:
  * File structure
  * Beatmap versions

# How it works

ReMapper is based around an input/output difficulty structure.

Essentially the idea is, you will have an input difficulty file, let's say `ExpertPlusNoArrows.dat`, that you will do mapping/lighting in your editor of choice. Players generally will not be playing on this difficulty. ([see how to exclude difficulties in the export](#automatic-zipping))

You will then import this difficulty file and modify it. After you're done, you will save the result to your output difficulty file. Let's say, `ExpertPlusStandard.dat`. 

```ts
const map = await rm.readDifficultyV3("ExpertPlusNoArrows", "ExpertPlusStandard");

map.allNotes.forEach(note => {
    note.beat += 1 // add 1 to each note's beat
})

map.save();
```
![image](https://github.com/Swifter1243/ReMapper/assets/61858676/1215e79b-2ac4-4978-b566-04012978c66f)

The advantage of this approach is that you get a clean slate for your effects every time you run your script. 

If we for example loaded the same difficulty up again over and over, our changes would be present from previous runs. This could cause unintended side effects such as the map growing potentially exponentially in size.

# Good things to know

### Managing Suggestions/Requirements
ReMapper does not manage requirements/suggestions! If you need a feature from a specific mod, please manage it like so:
```ts
map.require("Noodle Extensions")

// OR

map.require("Noodle Extensions", false) // to remove Noodle Extensions requirement, we specify an optional parameter for whether it will be required or not.

```
This example works verbatim for the `suggest` function.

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

### Automatic Zipping
Want to automatically zip your map for playtests or uploading? The `rm.exportZip` function has your back!

```ts
rm.exportZip(['ExpertPlusNoArrows']) // We can pass an array of difficulties to exclude from the zip, like our input difficulty!
```

### Working Directory

Want to script externally (outside of the map directory)? Before any difficulties are loaded, you can set a working directory like so:
```ts
rm.setWorkingDirectory("<path to map folder>")
```

From that point forward, any functions working with the map folder (such as [`exportZip`](#automatic-zipping)) will be relative to the working directory you set.

### Asynchronous Functions

https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous

If any functions return a `Promise`, they are asynchronous. This means your code may not necessarily wait for them to finish before moving on. This is useful for doing things such as sending out a bunch of requests to read/write things in your computer (I/O), and in the meantime running independent code.

```ts
const model = rm.getModel("<some model>") // accessing file, so it's an I/O operation

// do stuff that doesn't rely on "model"

const finishedModel = await model // declare that you're waiting for "model" to finish, store the result
```

* This is **NOT** multithreading! Everything is still a single thread, it's just that read/write requests are not CPU bound, so they can happen simultaneously. JS will simply prioritize what code to process depending on when requests are done.

Why this is important is that any functions that deal with I/O in ReMapper are going to do so asynchronously.

Often functions that are dealing with a difficulty will add their process to the difficulty's internal `awaitingCompletion` field. The difficulty's `save` function will automatically await all of those, so you don't need to worry about awaiting difficulty-bound stuff before saving.