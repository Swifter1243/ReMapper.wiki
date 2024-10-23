# Prerequisities

Learn about what an Info.dat files is before proceeding. https://bsmg.wiki/mapping/map-format/info.html

# Loading

ReMapper only loads Info.dat version `2.1.0` right now, but is designed around the `4.0.0` schema.

The Info.dat is loaded in one of two ways:

1. It is loaded after you create a beatmap.
2. It is loaded by calling the `rm.loadActiveInfo` function.

The reason it isn't loaded immediately is because you could change your [working directory](Overview#working-directory) before it's loaded.

