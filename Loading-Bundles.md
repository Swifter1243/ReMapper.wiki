# Prerequisites

- You should learn about how [vivify custom events](Vivify-Basics#events) work before continuing.
- For animated properties, learn about [heck animations](Heck-Tracks-and-Animation).

# Loading Bundles

ReMapper uses a "bundle loading" system by parsing the `bundleinfo.json` file outputted by [VivifyTemplate](https://github.com/Swifter1243/VivifyTemplate). The point of this system is to create abstractions from what's in the bundle in order to cut down on boilerplate code and make the assets feel more like native objects in the code.

It allows you to:

- See your available assets in-code (along with their properties)
- Use assets as objects instead of events
- Avoid typing/updating asset paths
- Update bundle checksums automatically

---

You can import the `bundleinfo.json` file at compile time using an import statement at the top of your `script.ts` file like so:
```ts
import * as bundleInfo from './bundleinfo.json' with { type: 'json' }
```

The `rm.loadBundle` function will then take in `bundleInfo` and return a typed list of [materials](Materials) and [prefabs](Prefabs) from your bundle.

```ts
const bundle = rm.loadBundle(bundleInfo)
```

**It will also update the [info file bundle checksums](Vivify-Basics#info-file-bundle-checksums) automatically.** If you want to disable this behavior, the second parameter in the `rm.loadBundle` determines whether this will happen.

```ts
const bundle = rm.loadBundle(bundleInfo, false) // false to not update Info.dat CRCs
```

# Updating Loaded Bundles

As it stands, Visual Studio Code does not automatically detect changes in the `bundleinfo.json` file and reimport accordingly.

This means that when you export your bundle again and change assets inside of it, you may not be working with those updated changes in code just yet.

In order to fix this, press `Ctrl + Shift + P` and run `Deno: Restart Language Server`. This will force the Deno plugin to reimport `bundleinfo.json` and your code should be up-to-date with the actual JSON file.

# Export Zip With Bundles

When distributing your map, you can use the [`exportZip` function](Overview#automatic-zipping).

By default, it does not include the bundle files. However, if you pass the `bundleInfo` as the third parameter, it will include them.

```ts
rm.exportZip(['ExpertPlusNoArrows'], undefined, bundleInfo)
```

**DO NOT UPLOAD THIS ZIP FILE TO BEATSAVER. IT DOES NOT HOST BUNDLE FILES. ONLY USE IT TO SEND TO PLAYTESTERS.**