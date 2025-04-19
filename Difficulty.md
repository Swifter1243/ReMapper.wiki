# Prerequisites

- Learn about [pipelines](Pipelines) before continuing.

# Reading Difficulties

Difficulties are attached to pipelines. You can read a difficulty in a pipeline by using the `rm.readDifficultyV3` function.

```ts
const map = await rm.readDifficultyV3(pipeline, 'ExpertPlusStandard')
```

When the pipeline is [exported](Pipelines#how-to-export-a-pipeline), this difficulty will be saved to the output destination.

# Managing Requirements/Suggestions

**ReMapper does not manage requirements/suggestions!** If you need a feature from a specific mod, please manage it like so:

```ts
map.require(MODS.NOODLE_EXTENSIONS)
```
```ts
map.suggest(MODS.CHROMA)
```

---

To remove a requirement/suggestion, pass `false` as the second parameter.

```ts
map.require(MODS.NOODLE_EXTENSIONS, false)
```
