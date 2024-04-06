## Here's what you need to do on a ***per map basis!***

This tutorial will be using [Visual Studio Code](https://code.visualstudio.com/).

Let's get our workspace setup! Inside of VSC, navigate to `File > Open Folder`. 
Navigate to the map that you are going to work on and double click it.

![image](https://github.com/Swifter1243/ReMapper/assets/61858676/f81d4b9d-68c1-458b-a604-ce15eb71a0be)

You should see the map's hierarchy in the file explorer. If you don't, click on the icon the red arrow is pointing to.

![image](https://github.com/Swifter1243/ReMapper/assets/61858676/8e15c081-cd05-43c6-b0c1-3eba3cd89059)

It is ***very important*** that VSC recognizes that we are working in this folder. Lots of things rely on our map being considered a workspace. In fact, we can save the state of our window as a file, so that we can just double click it again whenever we want to come back to it.

Navigate to `File > Save Workspace As...` and save the file in your map's folder.

![image](https://github.com/Swifter1243/ReMapper/assets/61858676/70a2ea45-e973-41ac-aaaa-5d3abf784d6c)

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