# Prerequisites

- You should learn about how [vivify custom events](Vivify-Custom-Events) work before continuing.

# Loading Bundles

The "bundle loading" system uses the `bundleinfo.json` file outputted by [VivifyTemplate](https://github.com/Swifter1243/VivifyTemplate).

You can import the JSON file at compile time using an import statement at the top of your file like so:
```ts
import * as bundleInfo from './bundleinfo.json' with { type: 'json' }
```

The `rm.loadBundle` function will then take in `bundleInfo` and return a typed list of [materials](#materials) and [prefabs](#prefabs) from your bundle.

```ts
const bundle = rm.loadBundle(bundleInfo)
```

---

The second parameter also determines whether to add the bundle CRCs from the `bundleInfo` to the Info.dat. It is true by default.

```ts
const bundle = rm.loadBundle(bundleInfo, false) // false to not update Info.dat CRCs
```

# Materials



# Prefabs