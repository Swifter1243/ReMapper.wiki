# What Is This?

Due to the consequences of ReMapper being a library that wraps around Beat Saber's JSON schema, there's a lot of inconsistent and undesirable property names compared to the base schema.

There's already the contrast between the Heck suite using human readable properties (such as `color`) and the base game which uses single letters (such as `c`).

Because of this, as well as a few properties being undescriptive or ugly, **ReMapper aliases some properties to something else**.

---

In order to minimize confusion, every page that includes JSON objects will have a **"Property Translations"** section that shows how properties in the base JSON translate to properties you write in ReMapper.

If you can't find a property translation on the page you're on, try traversing the **Prerequisites**, as they are hierarchical.

For example, [Notes](Basic-Notemods) are [Gameplay Objects](Gameplay-Objects) which are [Beatmap Objects](Beatmap-Objects). So any property for notes you would find in one of those 3.

# Ignored Aliases

I don't report aliases that:

- Have more nuance and are explained further on the page.
- Translate from either `customData` or `data` onto the object directly (e.g. `customData.size -> size`)
- Only differ from the underscore suffix (e.g. `_customData -> customData`)