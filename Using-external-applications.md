# Using external applications

The manager makes it easier to run some external applications used to mod games. This is very common is Skyrim modding where we sometimes need to run things like xedit, pgpatcher, dyndolod etc. 

The problem with these applications on linux is, while they do work, they expect the game to be installed in a windows enviroment and will not be able to find the games install path unless we manually set it

The manager helps by automatically running these applications with the arguments the applications need to find the installed game or by modifying the applications config to add the install path so we don't have to add it manually.

### Adding an application 

We are going to use SSEedit as the example in this guide, But all applications are done the same, with a couple exceptions.

**A quick note about xedit applications, From my testing they only seem to work if the game files are symlinked and not hardlinked. Editing a hardlinked plugin will not make any changes to it once saved. You will have to deploy with symlinks if you want to edit plugins with xedit, Then once saved, Press restore and the edited plugin will be moved to overwrite. The -o: output argument doesn't seem to do anything for these applications**

- First we download the application and extract it
- In the top right of the manager click the folder icon near the run exe/play button. This will open up the location of where we put our applications
- Add the extracted folder to this applications folder. The run exe dropdown scans this folder Recursively for the exe so the folder structure doesn't matter, I would put each application in it's own folder to keep it tidy
- Press the refresh button next to the folder icon
- The exe for the application will show up on the dropdown
- For SSEedit we can set where we want the output to be by clicking the cog next to the refresh button, You'll see the -d flag is automatiicaly set as well as the -o flag, We can choose which mod/folder we want SSEedit's output to go to. For SSEedit you'd usually just pick overwrite but for Pandora you might want to put it's output in an empty mod folder instead of overwrite. You can also add additional arguments here if you need to.
- **Make sure the game is deployed, otherwise the application will not see the right files**
- Run the one you want from the dropdown. It will be run using the same proton version and prefix that the game uses. The proton prefix will need to be set in the game's configuration but this should have been added automatically when you added the game.

### Exceptions

- Pandora works like it does in Mod Organiser 2, We don't add it to the applications folder, instead you add it as a mod. This will also make it show up on the exe dropdown list.
- Bodyslide and outfit studio is also added as a mod, Just make sure the game is deployed or it wont show up in the dropdown.

### Windows Requirements

Some applications require things like .net or vcredist to be installed. Since the prefix does not come with these we need to manually install them. The manager can also make this process easier. I'll use .net8 desktop runtime as an example but the others are the same

- Download the x64 version of the desktop runtime.
- In the manager press the Proton button at the top.
- select Run exe in this prefix
- Find and select the downloaded Runtime
- An installer should pop up after a few seconds. Navigate through it and install it.
- The runtime is now installed on the prefix and any application that needs it should now work.

Some applications, like pgpatcher require d3dcompiler47. You'll need protontricks to install this. When you press the Proton button at the top there is a run Protontricks button. Protontricks can take 10-20 seconds to show up.

When it does select, Select the default wineprefix > Install a windows dll or component > Check the one you want and press ok, This will install the selected component into the games prefix. The .net components can also be done this way but I've found the method above to be more reliable.

### Vramr, BENDr and ParallaxR

- These applications replace the bat files normally used to run these on windows with a python wrapper but they work the same
- Add the application to the applications folder as normal
- In the run exe dropdown select and run the .bat file for the application
- The manager intercepts this and runs the python wrapper instead. **Do not close the manager while these run**, you'll have to start again if you do.
- The original windows versions come with an anti sleep script that stops the system from turning off while they run, This does not work with these wrappers so you'll have to make sure your system doesn't automatically turn off while these run.
- **Disclaimer:** These applications/wrappers are experimental. These may not work for you or the output may not come out as intended. It's not up to the devs of these applications to fix this as they work fine on Windows
- These applications can also be very slow through proton compared to windows, There is nothing I can do about that.

### Suggestions

- If you want support for a thrid party application where you think the manager could help, Add it as a Suggested Feature.


