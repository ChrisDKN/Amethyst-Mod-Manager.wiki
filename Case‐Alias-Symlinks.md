## Case-Alias Symlinks

**This feature is not yet in stable** 

When deploying a Bethesda game you may notice that there are multiple Data folders and multiple copies of the same folder in the Data folder

<img width="155" height="162" alt="image" src="https://github.com/user-attachments/assets/4ccabbb1-68fd-4999-84b0-7cdba7934111" />

This is done to **decrease** loading times. Which sounds very counter Intuitive. But we need to understand how a game like Skyrim interacts with Proton and why it's such an issue in this game

### Why is Skyrim slow to load under proton?

- Windows filesystems are case-insensitive; Linux filesystems are case-sensitive. Wine bridges that gap in software.
- When a game asks for a file, Wine first tries an exact-case `stat()` - fast, one syscall. If the casing doesn't match what's on disk, Wine falls back to listing the entire directory and comparing every entry case-insensitively.
- The Creation Engine constantly asks for paths in casings that don't match the disk:
- INI reads use lowercase data\<PluginName>.ini, while the folder on disk is Data.
- Texture/terrain-LOD loads use uppercase Data\TEXTURES\..., while the folder on disk is usually never all uppercase.
- Mesh (NIF) files embed asset paths that are ~99% all-lowercase.
- The engine also repeatedly asks for Data\Data, a folder that never exists and proving a name is absent costs a full directory scan too
- On Windows this costs nothing, NTFS keeps a case-insensitive index, so every one of these resolves instantly. The engine has no reason not to be sloppy about casing, and never has been

This is neither an issue with Skyrim or Proton/Wine. Skyrim was designed for an NTFS filesystem where this issue doesn't exist. Wine is doing its job correctly. The issue is modded Skyrim can have hundreds of thousands of loose files and makes wine do its thing far too much

### Why this fix helps

- For each relevant directory, create symlinks named with the other casings, pointing at the real folder:
- `data` > `Data` and `DATA` > `Data` in the game root
- `textures` > `Textures`, `TEXTURES` > `Textures`, and so on for every subfolder of Data
- Now every casing the engine asks for exists on disk as a real path, so Wine's exact-case fast path hits on the first try, one `stat()`, no directory scan.

### TLDR

- Skyrim asks for a file in the TEXTURES folder
- That folder doesn't exist because it's called Textures
- Wine does a full directory scan and looks for Textures to give to the game
- This repeats for every single file, Every time there is a case mismatch wine has to do a full directory scan

### Benchmarks

The test was from pressing play in Steam to the Continue button in the game being clickable. Your hardware will affect this too

**Vanilla game (Only SKSE installed)**

- No case alias applied - ~31 seconds
- Case alias applied - ~31 seconds
- Launching SKSE Directly (No launch Via steam) - ~20 Seconds

Most of the time here (about 10-15 seconds) is steam taking its sweet time to launch the exe. The reason there is no difference is because vanilla only loads from BSA files which are not affected by this fix.

**Tested on my own modlist of ~500 mods**. 

- No case alias applied - ~2:45 average
- Case alias applied - ~1:35 average
- Case alias and [CRDW](https://www.nexusmods.com/skyrimspecialedition/mods/186434) ~1:15 Average

**Gate to Sovngarde**

- No case alias applied - ~18 Minute average
- Case alias applied - ~5 Minute average
- Case alias and [CRDW](https://www.nexusmods.com/skyrimspecialedition/mods/186434) ~4:45 Average

The Cached Recursive Directory Walk mod on its own is fine but the case alias fix is needed to fix the long initial load times. CRDW does not fully take affect until it has created a cache. This plugin only masks the issue caused by Wine after the cache is built but does not remove it like the case alias fix does

### Other info

- This feature can be turned off in the quick configure menu
- Most Bethesda games can use this feature but Skyrim probably benefits the most. Other games don't need this
