## Here's what you need to do *once per system*!

# Deno Installation

ReMapper requires Deno to work. Deno is the thing that will actually be compiling the TypeScript code and running it.

In order to install Deno, open a Windows Powershell terminal like so:

![image](https://github.com/Swifter1243/ReMapper/assets/61858676/83f86027-75d6-4dd7-9354-eacef2a84fdc)

Next, paste `irm https://deno.land/install.ps1 | iex` into the terminal and let it install!

![image](https://github.com/Swifter1243/ReMapper/assets/61858676/a0919a72-072a-4788-a8d6-2a463400a8f1)

## VSCode Plugin

If you are using VSCode, you will also need to install the extension. Head into the extensions tab on the side and install it.

![image](https://github.com/Swifter1243/ReMapper/assets/61858676/68bc77c9-2d26-4b94-91e3-f4863a2fb5e8)

# Setup Tool

ReMapper comes with a handy [setup tool](https://github.com/Swifter1243/ReMapper-Setup) which automatically adds all of the relevant ReMapper stuff for your map.

Install it in the Powershell window like before:

```
deno install --allow-all -f --reload https://raw.githubusercontent.com/Swifter1243/ReMapper-Setup/master/setup/rm_setup.ts
```

# Creating Output Playlist

When running scripts, you'll be obtaining an "output" copy of your map. You will need to have this end up in a playlist/folder you can play ingame. Luckily, [SongCore has a feature that allows you to create playlists fairly easily](https://github.com/Kylemc1413/SongCore/?tab=readme-ov-file#additional-song-folders).

First, locate your `Beat Saber_Data/CustomWIPLevels` folder and create a folder inside of it called `OutputMaps`.

![alt text](<images/output maps creation.png>)

Next, locate `UserData/SongCore/folders.xml` and open it in a text editor. Paste this inside:
```xml
<folders>
  <folder>
    <Name>Output Maps</Name>
    <Path>your path here</Path>
    <Pack>2</Pack>
    <WIP>True</WIP>
  </folder>
</folders>
```
* **You need to replace "your path here" with the path to the `OutputMaps` folder you created earlier.**

if you restart your game, you should see a new playlist show up where your output maps will be.

![alt text](<images/output maps ingame.png>)

- ⚠️ **The `R` hotkey in the song list will only hot reload `CustomWIPLevels`. If you want to reload the output maps in the song list, you should use `Ctrl + R`. Though, this will not matter for [hot reloading](Workflow#hot-reloading-maps) when inside of maps, or as long as you don't exit the practice menu.**

# Extras

### Blender Exporter

If you plan on importing primitive objects from [Blender](https://www.blender.org/) scenes into the map, you will need the ReMapper Blender Exporter.

Instructions on how to install this plugin are listed [here](https://github.com/Swifter1243/ReMapper-Blender-Exporter?tab=readme-ov-file#remapper-blender-exporter).

***

### Auto Script Refresh

If you want your script to reload when you save or when key files change (***HIGHLY RECOMMENDED!***) you will want [Denon](https://github.com/denosaurs/denon#denoland).

To install it, just run this command in a Powershell window:

```
deno install -qAf --unstable https://deno.land/x/denon/denon.ts
```

***

### [redacted]
