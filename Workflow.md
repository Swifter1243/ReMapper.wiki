# Previewing Maps On Desktop

An essential step in developing maps is setting up your game to work on desktop. This is referred to as "FPFC" (First Person Flying Controller). You'll need `fpfc` in your game's launch arguments in order to enable it.

By default, having the `fpfc` argument will make the game unplayable in VR. However, one of the core mods [SiraUtil](https://github.com/Auros/SiraUtil) allows you to switch in and out of FPFC by pressing G.

SiraUtil also gives you the ability to pause/unpause, and allows you to actually exit the song.

# Hot Reloading Maps

Something you'll want to consider for quick iteration is **hot reloading**.

https://github.com/Aeroluna/Heck/wiki/ReLoader

After setting this up, you'll be able to scrub the map and hot reload certain beatmap elements. However, hot reloading using space **does not reload the environment**.

In order to reload the environment, you should go into the `UserData/Heck.json` file and change `ReloadOnRestart` to `true`.

![img.png](<images/reload on restart.png>)

Now, whenever you reload the map using `r`, the environment will be reloaded as well.

# Focus Map In Song List

While you can [hot reload](#hot-reloading-maps) the contents of a difficulty, sometimes you may run into situations where you need to exit the map, refresh playlists, and re-enter it (such as when your `Info.dat` changes).

It can be frustrating to have to scroll through the entire song list to find your map again after doing so, so I typically take one of two approaches.

### Option 1

You can use [SongBrowser](https://github.com/halsafar/BeatSaberSongBrowser) to filter the song list to the name of your map. This means that every time you refresh playlists, your map will be the only one that shows up in the WIP tab.

The nice thing is that it also saves this filter upon quitting and restarting the game.

1. Click **"Filter By"** in the bottom of the song list. ![img.png](<images/songbrowser filter by.png>)
2. Click **"Search"**. ![img.png](<images/songbrowser search.png>)
3. Search for your map.![img.png](<images/songbrowser song search.png>)

Now whenever you press `r` to reload playlists, you can click on the WIP tab and it will focus your map immediately.

![img.png](<images/songbrowser result.png>)

### Option 2

You can use [BetterSongList](https://github.com/kinsi55/BeatSaber_BetterSongList) to keep your position in the song list when you reload.

The advantage of this approach is that you don't need to filter for your song, but the disadvantage is that you will need to find it in the list again every time your game is restarted.

However, BetterSongList is considered more modern than SongBrowser and is typically supported faster and in newer versions.