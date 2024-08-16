# Parameters

Beat Saber's fog shader is split into 2 parts, a height fog that dissolves objects vertically, and a distance fog that engulfs objects based on how far they are from the viewer.

The shader has 4 parameters:
- `attenuation` The rate of distance fog accumulation (could be thought of as "visibility")
- `offset` The distance from the player that distance fog starts
- `startY` The Y value at which objects get completely dissolved by height fog
- `height` The height of the region where objects are effected by height fog

These are explained more thoroughly and visually [here](https://github.com/Nasafrasa/MapScripts/wiki/RM3.4#base-environment-documentaion), but the code snippets are out of date.