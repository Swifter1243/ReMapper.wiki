# Prerequisities

Learn about what an Info.dat files is before proceeding. https://bsmg.wiki/mapping/map-format/info.html

# Active Info

The active info is the Info.dat which is loaded for the current difficulty. It is loaded in one of two ways:

1. It is loaded after you create a difficulty.
2. It is loaded by calling the `rm.loadActiveInfo` function.

The reason it isn't loaded immediately is so you can change your [working directory](Overview#working-directory) before loading it.

ReMapper only loads Info.dat version `2.1.0` right now, but is designed around the `4.0.0` schema.

---

You can grab the current active info by using the `rm.getActiveInfoAsV2` function.

```ts
const info = rm.getActiveInfoAsV2()
```

You can then access and change properties on it.

---

The active info is saved when the program closes, or when `rm.saveActiveInfo` is called.

