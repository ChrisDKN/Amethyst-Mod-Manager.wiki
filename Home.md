<p align="center">
  <img width="160" src="https://raw.githubusercontent.com/ChrisDKN/Amethyst-Mod-Manager/main/src/icons/Logo.png" alt="Amethyst logo">
</p>

<h1 align="center">Amethyst Mod Manager Wiki</h1>

<p align="center">
  A mod manager for Linux.
</p>

<p align="center">
  <a href="https://github.com/ChrisDKN/Amethyst-Mod-Manager">GitHub</a> |
  <a href="https://www.nexusmods.com/site/mods/1714">Nexus</a> |
  <a href="https://github.com/ChrisDKN/Amethyst-Mod-Manager/releases">Releases</a> |
  <a href="https://github.com/ChrisDKN/Amethyst-Mod-Manager/issues">Report an issue</a> |
  <a href="https://ko-fi.com/chrisdkn">Ko-Fi</a>
</p>

---

<!-- FILL (optional): a screenshot of the main window, e.g.
<p align="center"><img width="800" src="https://raw.githubusercontent.com/ChrisDKN/Amethyst-Mod-Manager/main/src/icons/ui.png" alt="Amethyst UI"></p>
-->

## New here? Start here

1. **[Install Amethyst](2.-Installing)** - AppImage, Flatpak or AUR.
2. **[Install your first mod](3.-Installing-a-mod)** - from a zip, the Downloads tab, or straight from Nexus.
3. **[Deploy](5.-Deploy-and-Restore)** - move the modded files into the game, then launch it however you normally do.

---

## Contents

### Getting started

| Page | What's in it |
|---|---|
| [1. FAQ](1.-FAQ) | Why `Data_core` exists, hardlinks vs symlinks, folder casing, which games get added, "my mod won't work". |
| [2. Installing](2.-Installing) | Installing, updating and uninstalling Amethyst itself, plus pre-release builds. |

### Managing mods

| Page | What's in it |
|---|---|
| [3. Installing a mod](3.-Installing-a-mod) | The four ways to install a mod, and how to remove one. |
| [3.01 Mod Files Tab](3.01-Mod-Files-Tab) | Disable files, change what counts as top level, preview images and text, pack/unpack BSA/BA2. |
| [3.3 Updating a Mod](3.3-Updating-a-Mod) | Update checks, the version picker, and Quick Update. |
| [3.4 Installing a collection](3.4-Installing-a-collection) | Nexus collections for premium and free users, updating, and recovering from a crash mid-install. |
| [3.2 Profile Specific Saves](3.2-Profile-Specfic-Saves) | Keeping saves per profile - the Bethesda option and the custom path option. |

### Load order and conflicts

| Page | What's in it |
|---|---|
| [3.1 Understanding Conflicts](3.1-Understanding-Conflicts) | Loose file vs BSA/BA2 conflicts, what each flag means, the Show Conflicts window. |
| [4. Using Separators](4.-Using-Separators) | Grouping the modlist, separator locks, custom deployment paths. |
| [4.1 Root folder building](4.1-Root-folder-building) | Getting files into the game's root folder instead of the mod folder. |

### Deploying and playing

| Page | What's in it |
|---|---|
| [5. Deploy and Restore](5.-Deploy-and-Restore) | What deploy and restore actually do, best practices, runtime generated files, script extenders. |
| [9. CLI Mode](9.-CLI-Mode) | Deploy and restore from a terminal or a Steam shortcut - handy for Gaming Mode. |

### Tools and advanced

| Page | What's in it |
|---|---|
| [6. Using external applications](6.-Using-external-applications) | The wizard menu: Pandora, BodySlide, PGPatcher, TTW and friends. |
| [7. Adding a custom game](7.-Adding-a-custom-game.) | Every option in the custom game editor, with worked examples. |
| [8. Exporting a profile](8.-Exporting-a-profile) | Export a profile as a file others can import, or as a short share code. |

### Reference

| Page | What's in it |
|---|---|
| [9.1 Keybinds](9.1-Keybinds) | Every keyboard shortcut. |

---

## Supported games

<table>
<tr>
  <th>Game</th><th>Notes</th>
  <th>Game</th><th>Notes</th>
</tr>
<tr><td>7 Days to Die</td><td></td><td>Oblivion</td><td></td></tr>
<tr><td>Abiotic Factor</td><td></td><td>Oblivion Remastered</td><td></td></tr>
<tr><td>Baldur's Gate 3</td><td></td><td>Pacific Drive</td><td></td></tr>
<tr><td>Blade &amp; Sorcery</td><td></td><td>Palworld</td><td></td></tr>
<tr><td>Crash Bandicoot 4</td><td></td><td>Payday 2</td><td></td></tr>
<tr><td>Cyberpunk 2077</td><td></td><td>Planet Zoo</td><td></td></tr>
<tr><td>Darktide</td><td></td><td>Pragmata</td><td></td></tr>
<tr><td>Devil May Cry 5</td><td></td><td>Ready Or Not</td><td></td></tr>
<tr><td>Dragon Age Origins</td><td></td><td>Red Dead Redemption 2</td><td></td></tr>
<tr><td>Dragons Dogma 2</td><td></td><td>Resident Evil</td><td>2, 3, 4, 7, Village, Requiem</td></tr>
<tr><td>Enderal</td><td>Normal and SE</td><td>Rimworld</td><td></td></tr>
<tr><td>Expedition 33</td><td></td><td>RuneScape: Dragonwilds</td><td></td></tr>
<tr><td>Fallout 3</td><td>Normal and Goty</td><td>Schedule 1</td><td></td></tr>
<tr><td>Fallout 4</td><td>Normal and VR</td><td>Skyrim</td><td>Normal, SE and VR</td></tr>
<tr><td>Fallout 76</td><td></td><td>Slay The Spire 2</td><td></td></tr>
<tr><td>Fallout New Vegas</td><td></td><td>Slime Rancher</td><td></td></tr>
<tr><td>FF VII Remake Intergrade</td><td></td><td>Spyro Reignited Trilogy</td><td></td></tr>
<tr><td>FF XII: The Zodiac Age</td><td></td><td>Stalker 2</td><td></td></tr>
<tr><td>Gothic 1 Remake</td><td></td><td>Stardew Valley</td><td></td></tr>
<tr><td>Green Hell</td><td></td><td>Starfield</td><td></td></tr>
<tr><td>Hogwarts Legacy</td><td></td><td>StarRupture</td><td></td></tr>
<tr><td>Hollow Knight: Silksong</td><td></td><td>Stellar Blade</td><td></td></tr>
<tr><td>Jagged Alliance 3</td><td></td><td>Street Fighter 6</td><td></td></tr>
<tr><td>Kingdom Come Deliverance</td><td>1 and 2</td><td>Subnautica</td><td></td></tr>
<tr><td>Kingdom Hearts 3</td><td></td><td>Subnautica 2</td><td></td></tr>
<tr><td>Lethal Company</td><td></td><td>Subnautica Below Zero</td><td></td></tr>
<tr><td>Marvel Rivals</td><td></td><td>Supermarket Simulator</td><td></td></tr>
<tr><td>MechWarrior 5: Mercenaries</td><td></td><td>SW: Jedi Fallen Order</td><td></td></tr>
<tr><td>Mewgenics</td><td></td><td>TCG Card Shop Simulator</td><td></td></tr>
<tr><td>Monster Hunter Rise</td><td></td><td>The Last Caretaker</td><td></td></tr>
<tr><td>Monster Hunter Wilds</td><td></td><td>The Sims 4</td><td></td></tr>
<tr><td>Monster Hunter World</td><td></td><td>Valheim</td><td></td></tr>
<tr><td>Morrowind</td><td>Normal and OpenMW</td><td>Windrose</td><td></td></tr>
<tr><td>Mount &amp; Blade II: Bannerlord</td><td></td><td>Witcher 3</td><td></td></tr>
<tr><td>My Summer Car</td><td></td><td>X4 Foundations</td><td></td></tr>
<tr><td>No Mans Sky</td><td></td><td></td><td></td></tr>
</table>

## Something wrong or missing?

- Bugs and game requests: [open an issue](https://github.com/ChrisDKN/Amethyst-Mod-Manager/issues). Include as much detail as you can - for game requests, describe how modding works for that game.

<!--
  Page naming convention: pages are numbered so the sidebar sorts sensibly.
  When adding a page, give it the next number in its section, then add it to the
  Contents table above and to _Sidebar.md.
-->
