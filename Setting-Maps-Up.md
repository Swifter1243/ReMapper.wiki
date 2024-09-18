## Here's what you need to do on a ***per map basis!***

# Setting Up Workspace

This tutorial will be using [Visual Studio Code](https://code.visualstudio.com/).

Let's get our workspace setup! Inside of VSCode, navigate to `File > Open Folder`. 
Navigate to the map that you are going to work on and double click it.

![image](https://github.com/Swifter1243/ReMapper/assets/61858676/f81d4b9d-68c1-458b-a604-ce15eb71a0be)

You should see the map's hierarchy in the file explorer. If you don't, click on the icon the red arrow is pointing to.

![image](https://github.com/Swifter1243/ReMapper/assets/61858676/8e15c081-cd05-43c6-b0c1-3eba3cd89059)

It is ***very important*** that VSCode recognizes that we are working in this folder. Lots of things rely on our map being considered a workspace. In fact, we can save the state of our window as a file, so that we can just double click it again whenever we want to come back to it.

Navigate to `File > Save Workspace As...` and save the file in your map's folder.

![image](https://github.com/Swifter1243/ReMapper/assets/61858676/70a2ea45-e973-41ac-aaaa-5d3abf784d6c)

Finally, we are going to tell VSCode that we are using Deno for this project.

Open the Command Palette with `Ctrl + Shift + P` and search for `Deno: Enable`. Click on it, and yes to everything.

![image](https://github.com/Swifter1243/ReMapper/assets/61858676/fabdbd52-919f-4435-877d-0e43a5506595)


# Adding Script Files

Now it's time to use that [setup tool](https://github.com/Swifter1243/ReMapper/wiki/Installing-ReMapper#setup-tool) from before!

Navigate to `Terminal > New Terminal` to open an integrated Powershell window in your map's directory.

![image](https://github.com/Swifter1243/ReMapper/assets/61858676/39312ed5-b859-4718-b948-37c64825127b)

Assuming you did everything correctly, you should see your project's path in the terminal window.

![image](https://github.com/Swifter1243/ReMapper/assets/61858676/58888500-dd7b-4d08-9db1-9d3305a9c731)

We will now simply type `rm_setup` inside of the terminal to add the necessary files for scripting.

Assuming it runs successfully, you should see some new files in your file hierarchy! Go ahead and click into the `script.ts` file.

![image](https://github.com/Swifter1243/ReMapper/assets/61858676/dd665faf-a757-4b50-8562-4ee38ff1f713)

You should see something along the lines of:

```ts
import * as rm from "https://deno.land/x/remapper@<some version>/src/mod.ts"

const map = await rm.readDifficulty("ExpertPlusLawless", "ExpertPlusStandard");

// ----------- { SCRIPT } -----------


// Example: Run code on every note!

// map.notes.forEach(note => {
//     console.log(note.time)
// })


// ----------- { OUTPUT } -----------

map.save();
```

This is the bare minimum script. It currently will try to load `ExpertPlusLawless.dat` for you to script on, and saves it into `ExpertPlusStandard.dat`. We can worry about that later, but it's important to note your script will report an error if neither can be found in the map!

# Running The Script

If this is your first time using the latest version of ReMapper, the link in the `import * as rm` statement will give you trouble saying that the dependency is unresolved! This is because Deno saves packages to a cache on your computer, but not automatically. 

In order to cache the ReMapper package onto your computer, hover over the URL in the statement and hold alt. You should see a `Quick Fix` option. Press it and select the option that lets you cache the dependency.

![image](https://github.com/user-attachments/assets/ee388084-8e78-442f-9ae2-6b0eb924d13f)
![image](https://github.com/user-attachments/assets/463ea227-690c-47c7-ba1b-e96c98d13186)

***

Now, in order to run the script, we have two options, both go in the terminal:

### Standard Deno

```
deno run --no-check --allow-all script.ts
```

With this method, you will run this in the terminal each time you want to run the script. Though, you can press the up arrow on your keyboard inside of the terminal to bring up the same command again!

### Denon

```
denon rm
```

This will call upon the `scripts.json` that should be in your map directory to automatically run the Deno command each time key files are refreshed. This will trigger even if you save your script.ts (`Ctrl + S`) without having any changes!