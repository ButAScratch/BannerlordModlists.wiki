# Method Two

[Bannerlord Mod Launcher]: https://www.nexusmods.com/mountandblade2bannerlord/mods/265
[Mod Organizer 2]: https://github.com/ModOrganizer2/modorganizer/releases/latest

**Mod Organizer 2 uses virtual file system, meaning unless you manually place them there, no mods will ever actually touch your game install, insuring you'll always have a clean and working version of Bannerlord you can fall back to. It also means you will be able to have multiple mod lists in a very clean way.** I vastly prefer it over Vortex for stability reasons.

- Download the [Bannerlord Mod Launcher]. Extract it to your game's directory.
- Download and install [Mod Organizer 2] portable. (The 7z version.)
- Create a folder called `Bannerlord Mod Lists`. Inside of that, create a subfolder named `MO2`. (For example, `E:\SSD Modding\Bannerlord Mod Lists\MO2` is where I would install it.)
- Start `ModOrganizer.exe`, and create  a new global instance. Select Bannerlord as the game to manage. Name the instance something you can use to identify that particular mod list.
- Select the location to be a new folder inside of the Bannerlord Mod Lists folder you created, and give that folder the same name you gave the instance in the last step. Using my previous example again, this location would be `E:\SSD Modding\Bannerlord Mod Lists\Personal`
- Skip or read the tutorial if it prompts you.
- To the left of the `Run` button located on the right, click the dropdown menu. Then click `<Edit...>`, then select the blue plus icon, and click `Add from file...`. Navigate to where you installed the Bannerlord Mod Launcher, and select it.
- Next, here go into the settings page (Wrench & screwdriver icon on the top icon bar), then navigate to the `Nexus` tab and log in. Then click `Associate with "Download with manager"` links. From now on when you're downloading a mod through the Nexus, navigate to the `Files` tab and click `Download with manager`.

### Every time you want to start the game from now on, start Mod Organizer 2. Then launch the Bannerlord Mod Launcher from there, and *then* start the game through that.

### How to have multiple mod lists with Method 2

- In the top left of MO2, click the icon with two arrows making a circle.
- From there, click `Create new instance`. Then click `Create a global instance`.
- After that, select Bannerlord, then name it something you can use to identify that particular mod list.
- Click `Show Advanced Options` and switch the Downloads directory to the downloads folder of your first modlist. (It will look something like `E:\SSD Modding\Bannerlord Mod Lists\YourModList\downloads`).
- Select the location to be a new folder inside of the Bannerlord Mod Lists folder you created, and give that folder the same name you gave the instance in the last step.
- From now on, click that same icon with the arrows making a circle to switch between your modlists.

### How to update a mod through MO2

- To check your installed mods for updates, right click on any mod in the left pane, select `All Mods` then `Check for updates`. MO2 will then only show you the mods that have an available update.
- Visit the Nexus page for the mod (Can be done by right clicking on mod that needs updating) and download the new version through MO2. Then install it, and click `Replace` if it prompts you. If it does not prompt you, right click on the old version of the mod and select `Remove Mod...`.


### How to install a minor patch using MO2

- I'll use Detailed Character Creation as an example. To install the `Body sliders and additional customization` patch for DCC, you would first download and install the mod's main file. Then download the patch.
- In the left pane of MO2 right click on the mod you're trying to patch, then click `Open in Explorer.` Go back into MO2, and start installing the patch. Click `Manual` if it gives you the option.
- This is where things can change depending on the mod. If MO2 is saying `The content of <modules> does not look valid.` in the prompt, ignore it. Expand the file tree inside of the box.
- Look back at the original mod's file tree that you opened before. You want to make the patch's tree inside of MO2 match the original's as if <modules> was your `mods` folder in the MO2 structure.
- So in the case of Detailed Character creation, the path of the original mod is `...\mods\Detailed Character Creation`. This means we would want to right click on `Modules` inside of the MO2 prompt, and click `Set as <modules> directory`. This will bring `zzCharacterCreation` to the very top of the tree, and will allow it to overwrite the original files.
- Click `OK`, then `Ignore`, then `Merge`.