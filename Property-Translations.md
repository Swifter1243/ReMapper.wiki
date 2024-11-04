# What Is This?

For a couple reasons, the base JSON schema for the game is quite undesireable.

- In the difficulty JSON, the Heck suite uses human readable properties (such as `color`) and the base game uses single letters (such as `c`).
- The above point is not the case for the Info.dat, which prepends everything with underscores (e.g. `_beatmapFilename`).
- Some properties are un-descriptive, such as `_mainEffectGraphicsSettings`.

Because of this, **ReMapper aliases some properties to something else**.

---

In order to minimize confusion, every page that includes JSON objects will have a **"Property Translations"** section that shows how properties in the base JSON translate to properties you write in ReMapper.

If you can't find a property translation on the page you're on, try traversing the **Prerequisites**, as they are hierarchical.

For example, [Notes](Basic-Notemods) are [Gameplay Objects](Gameplay-Objects) which are [Beatmap Objects](Beatmap-Objects). So any property for notes you would find in one of those 3 pages.

# Ignored Aliases

I don't report aliases that:

- Have more nuance and are explained further on the page.
- Translate from either `customData` or `data` onto the object directly (e.g. `customData.size -> size`)
- Only differ from the underscore suffix (e.g. `_customData -> customData`)