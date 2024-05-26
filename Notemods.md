## Prerequisite

Make sure you've read about Heck's [object properties](https://github.com/Aeroluna/Heck/wiki/Objects) as well as [animation properties](https://github.com/Aeroluna/Heck/wiki/AnimationProperties) to understand how to manipulate notes.

# Iterating Notes

An `AbstractDifficulty` has arrays for all of the notes types; `notes`, `bombs`, `arcs`, and `chains`. It also has an `allNotes` union array which combines all of these. 

* Note: pushing to the union array will not reflect the respective arrays in the difficulty!

An example of iterating every note in the difficulty and, adding a track to them for example, is as follows:

```js
map.allNotes.forEach(note => {
    note.track.add('someTrack')
})
```

* Note: `map` is assumed to be your `AbstractDifficulty`

## Specifying Note Subtypes

Whatever array you're iterating will only give you access to the properties that all of the notes in the array have. If you try to iterate the `allNotes` array intending to edit `spawnEffect` for example, you'll get an error:

![image](https://github.com/Swifter1243/ReMapper/assets/61858676/620cf6ab-062c-4a36-b4b2-20d82f07e58b)

The issue is that `Arc` does not have the `spawnEffect` property, so TypeScript won't let you modify it incase you happen to iterate an `Arc`.

In order to get around this, you need to tell TypeScript that at runtime you are only going to change `spawnEffect` on the notes that have it. You can do this with a simple if statement, and it should recognize that you have access to that property inside of the if statement.

![image](https://github.com/Swifter1243/ReMapper/assets/61858676/f4e1251f-4832-4e77-b597-2b6bbfc998be)
