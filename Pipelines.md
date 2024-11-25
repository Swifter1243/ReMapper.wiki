# Prerequisites

- You should make yourself familiar with [how beatmap projects are structured](https://bsmg.wiki/mapping/map-format.html) before continuing, such that you understand roughly what files are in a beatmap and what they do.

# What Are Pipelines?

Pipelines represent an input and output beatmap. Your map files (Info.dat, difficulties.. etc.) will go through the pipeline (your script) and be outputted to an output directory.

![alt text](images/pipeline%20visualization.png)

# How To Create A Pipeline

A pipeline is created with the `rm.createPipeline` function.

```ts
const pipeline = await rm.createPipeline()
```

By default it will work in the script's execution directory, but you can provide a path to an `Info.dat` file that you want to create the pipeline from.

```ts
const pipeline = await rm.createPipeline({
    infoPath: "C:/Users/swift/BSManager/SharedContent/CustomWIPLevels/Map/Info.dat"
})
```

# How To Export A Pipeline

Use the `export` function on a pipeline in order to export it to an output directory.

```ts
pipeline.export({
    outputDirectory: '../OutputMaps'
})
```

`outputDirectory` is not the folder of the output map, but it's the folder where the output map will be nested inside.

```
OutputMaps
└── Map
    ├── Info.dat
    ├── song.ogg
    ├── cover.png
    ├── ExpertPlusStandard.dat
    ...
```

You can optionally change the output folder name with the `outputFolderName` field.

```ts
pipeline.export({
    outputDirectory: '../OutputMaps',
    outputFolderName: 'My Map'
})
```

## Zipping Map Files

In the `export` function for a pipeline, you can provide a `zip` object with some additional parameters.

```ts
pipeline.export({
    outputDirectory: '../OutputMaps',
    zip: {
        /** Name of the .zip. */
        name: 'My Map',
        /** (Optional) Add bundles to the zip. Only do this if you're distributing to friends, don't include these files in a BeatSaver upload. */
        includeBundles: true
    }
})
```

This will create the zip in the script execution directory.