<p align="center">
  <img width="160 alt="image" src="https://github.com/user-attachments/assets/796bf420-9d45-491d-85a4-a04fabb0c719" />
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

## New here? Start here

1. **[Install Amethyst](2.-Installing)** - AppImage, Flatpak or AUR.
2. **[Install your first mod](3.-Installing-a-mod)** - from a zip, the Downloads tab, or straight from Nexus.
3. **[Deploy](5.-Deploy-and-Restore)** - move the modded files into the game, then launch it however you normally do.

---

## Contents

### Getting started

| Page | What's in it |
|---|---|
| [FAQ](1.-FAQ) | Why `Data_core` exists, hardlinks vs symlinks, folder casing, which games get added, "my mod won't work". |
| [Installing](2.-Installing) | Installing, updating and uninstalling Amethyst itself, plus pre-release builds. |

### Managing mods

| Page | What's in it |
|---|---|
| [Installing a mod](3.-Installing-a-mod) | The four ways to install a mod, and how to remove one. |
| [Mod Files Tab](3.01-Mod-Files-Tab) | Disable files, change what counts as top level, preview images and text, pack/unpack BSA/BA2. |
| [Updating a Mod](3.3-Updating-a-Mod) | Update checks, the version picker, and Quick Update. |
| [Installing a collection](3.4-Installing-a-collection) | Nexus collections for premium and free users, updating, and recovering from a crash mid-install. |
| [Creating and uploading a collection](Creating-a-Nexus-Collection) | Creating and uploading Nexus collections |
| [Mods not working](3.6-Mods-not-working) | Pointers on how to diagnose problematic mods |
| [Profile Specific Saves](3.2-Profile-Specfic-Saves) | Keeping saves per profile - the Bethesda option and the custom path option. |
| [Grouping Mods](Grouping-Mods) | Using the mod grouping feature |

### Load order and conflicts

| Page | What's in it |
|---|---|
| [Understanding Conflicts](3.1-Understanding-Conflicts) | Loose file vs BSA/BA2 conflicts, what each flag means, the Show Conflicts window. |
| [Using Separators](4.-Using-Separators) | Grouping the modlist, separator locks, custom deployment paths. |
| [Profile Groups](Profile-Groups) | How to group profile together |
| [Root folder building](4.1-Root-folder-building) | Getting files into the game's root folder instead of the mod folder. |

### Deploying and playing

| Page | What's in it |
|---|---|
| [Deploy and Restore](5.-Deploy-and-Restore) | What deploy and restore actually do, best practices, runtime generated files, script extenders. |
| [Case Alias Symlinks (Faster Loading)](Case-Alias-Symlinks) | Explains how Bethesda games can be made to load faster under Proton |
| [CLI Mode](9.-CLI-Mode) | Deploy and restore from a terminal or a Steam shortcut - handy for Gaming Mode. |

### Guides

| Page | What's in it |
|---|---|
| [Installing VNV and TTW](3.5-Installing-Viva-New-Vegas-and-Tale-of-Two-Wastelands) | Guide to installing VNV or TTW using the in app wizard |

### Tools and advanced

| Page | What's in it |
|---|---|
| [Using external applications](6.-Using-external-applications) | The wizard menu: Pandora, BodySlide, PGPatcher, TTW and friends. |
| [Adding a custom game](7.-Adding-a-custom-game.) | Every option in the custom game editor, with worked examples. |
| [The nif viewer](6.1-The-Nif-viewer) | Using the nif viewer to preview mesh files |
| [Exporting a profile](8.-Exporting-a-profile) | Export a profile as a file others can import, or as a short share code. |

### Reference

| Page | What's in it |
|---|---|
| [Keybinds](9.1-Keybinds) | Every keyboard shortcut. |
| [Launch Options](9.3-Launch-options) | Env vars and command line arguments |
| [Known Issues](9.2-Known-Issues) | A list of issues or missing features that I'm aware of. |

---

## Supported games

<table>
<tr>
  <th>Game</th><th>Notes</th>
  <th>Game</th><th>Notes</th>
</tr>
<tr><td>7 Days to Die</td><td></td><td>NieR: Automata</td><td></td></tr>
<tr><td>Abiotic Factor</td><td></td><td>Nivalis Nights</td><td></td></tr>
<tr><td>Balatro</td><td></td><td>No Man's Sky</td><td></td></tr>
<tr><td>Baldur's Gate 3</td><td></td><td>Oblivion</td><td></td></tr>
<tr><td>Blade and Sorcery</td><td></td><td>Oblivion Remastered</td><td></td></tr>
<tr><td>Bloons TD6</td><td></td><td>Outbound</td><td></td></tr>
<tr><td>Clair Obscur: Expedition 33</td><td></td><td>Pacific Drive</td><td></td></tr>
<tr><td>Coral Island</td><td></td><td>Palworld</td><td></td></tr>
<tr><td>Crash Bandicoot 4</td><td></td><td>Pathfinder: Kingmaker</td><td></td></tr>
<tr><td>Cult of the Lamb</td><td></td><td>Pathfinder: Wrath of the Righteous</td><td></td></tr>
<tr><td>Cyberpunk 2077</td><td></td><td>Payday 2</td><td></td></tr>
<tr><td>Daggerfall Unity</td><td>Native Linux build</td><td>Peak</td><td></td></tr>
<tr><td>Darktide</td><td></td><td>Phantom Blade Zero</td><td></td></tr>
<tr><td>Devil May Cry 5</td><td></td><td>Planet Zoo</td><td></td></tr>
<tr><td>Dragon Age Origins</td><td></td><td>Pragmata</td><td></td></tr>
<tr><td>Dragons Dogma 2</td><td></td><td>Prey (2017)</td><td></td></tr>
<tr><td>DragonSword: Awakening</td><td></td><td>Project Zomboid</td><td></td></tr>
<tr><td>Dressmaker</td><td></td><td>Pseudoregalia</td><td></td></tr>
<tr><td>Dynasty Warriors 3: Remastered</td><td></td><td>R.E.P.O</td><td></td></tr>
<tr><td>Dyson Sphere Program</td><td></td><td>Ready Or Not</td><td></td></tr>
<tr><td>Elden Ring</td><td></td><td>Red Dead Redemption 2</td><td></td></tr>
<tr><td>Elden Ring Nightreign</td><td></td><td>Resident Evil</td><td>2, 3, 4, 7, Village, Requiem</td></tr>
<tr><td>Enderal</td><td>Normal and SE</td><td>Rimworld</td><td></td></tr>
<tr><td>Fallout 3</td><td>Normal and GOTY</td><td>Risk of Rain 2</td><td></td></tr>
<tr><td>Fallout 4</td><td>Normal and VR</td><td>RuneScape: Dragonwilds</td><td></td></tr>
<tr><td>Fallout 76</td><td></td><td>Schedule 1</td><td></td></tr>
<tr><td>Fallout New California (GOG)</td><td></td><td>SCUM</td><td></td></tr>
<tr><td>Fallout New Vegas</td><td></td><td>Skyrim</td><td>Normal, SE and VR</td></tr>
<tr><td>FF VII Rebirth</td><td></td><td>Slay The Spire 2</td><td></td></tr>
<tr><td>FF VII Remake Intergrade</td><td></td><td>Slime Rancher</td><td></td></tr>
<tr><td>FF XII: The Zodiac Age</td><td></td><td>Spyro Reignited Trilogy</td><td></td></tr>
<tr><td>Final Fantasy: Resonance</td><td></td><td>Stalker 2</td><td></td></tr>
<tr><td>Gothic 1 Remake</td><td></td><td>Star Wars: Outlaws</td><td></td></tr>
<tr><td>Graveyard Keeper 2</td><td></td><td>Star Wars: Zero Company</td><td></td></tr>
<tr><td>Green Hell</td><td></td><td>Stardew Valley</td><td></td></tr>
<tr><td>Grim Dawn</td><td></td><td>Starfield</td><td></td></tr>
<tr><td>Grounded</td><td>1 and 2</td><td>StarRupture</td><td></td></tr>
<tr><td>Hades</td><td></td><td>Stellar Blade</td><td></td></tr>
<tr><td>Hades II</td><td></td><td>Street Fighter 6</td><td></td></tr>
<tr><td>Halo: Campaign Evolved</td><td></td><td>Subnautica</td><td></td></tr>
<tr><td>Hogwarts Legacy</td><td></td><td>Subnautica 2</td><td></td></tr>
<tr><td>Hollow Knight: Silksong</td><td></td><td>Subnautica: Below Zero</td><td></td></tr>
<tr><td>ICARUS</td><td></td><td>Supermarket Simulator</td><td></td></tr>
<tr><td>Infection Free Zone</td><td></td><td>SW: Jedi Fallen Order</td><td></td></tr>
<tr><td>Inscryption</td><td></td><td>Tainted Grail: The Fall of Avalon</td><td></td></tr>
<tr><td>Jagged Alliance 3</td><td></td><td>TCG Card Shop Simulator</td><td></td></tr>
<tr><td>Kingdom Come: Deliverance</td><td>1 and 2</td><td>The Blood of Dawnwalker</td><td></td></tr>
<tr><td>Kingdom Hearts 3</td><td></td><td>The First Berserker: Khazan</td><td></td></tr>
<tr><td>Knights of the Old Republic</td><td></td><td>The Last Caretaker</td><td></td></tr>
<tr><td>Knights of the Old Republic II</td><td></td><td>The Sims 3</td><td></td></tr>
<tr><td>Lethal Company</td><td></td><td>The Sims 4</td><td></td></tr>
<tr><td>Marvel Rivals</td><td></td><td>The Witcher</td><td></td></tr>
<tr><td>MechWarrior 5: Mercenaries</td><td></td><td>The Witcher 3</td><td></td></tr>
<tr><td>Melvor Idle 2</td><td></td><td>Ultrakill</td><td></td></tr>
<tr><td>Mewgenics</td><td></td><td>V Rising</td><td></td></tr>
<tr><td>Monster Hunter Rise</td><td></td><td>Valheim</td><td></td></tr>
<tr><td>Monster Hunter Wilds</td><td></td><td>Voices Of The Void</td><td></td></tr>
<tr><td>Monster Hunter World</td><td></td><td>Warhammer 40,000: Rogue Trader</td><td></td></tr>
<tr><td>Morrowind</td><td>Normal and OpenMW</td><td>Windrose</td><td></td></tr>
<tr><td>Mount &amp; Blade II: Bannerlord</td><td></td><td>X4: Foundations</td><td></td></tr>
<tr><td>My Summer Car</td><td></td><td></td><td></td></tr>
</table>

## Building from source

You’ll need Git, CPython 3.12 or newer with `venv` and `pip`, Rust and Cargo 1.88 or newer, and a C toolchain that provides `cc`. The commands below install [Meson](https://mesonbuild.com/), Ninja, and Amethyst’s Python dependencies into a virtual environment.

A native 7-Zip binary (`7zz` or `7z`) on your `PATH` is strongly recommended for faster extraction and wider archive compatibility.

```bash
git clone https://github.com/ChrisDKN/Amethyst-Mod-Manager.git
cd Amethyst-Mod-Manager
python3 -m venv .venv
source .venv/bin/activate
python -m pip install meson ninja -r src/requirements.txt

native/amethyst_filegraph/build.sh
meson setup builddir --prefix="$VIRTUAL_ENV" -Dpython.install_env=venv
meson install -C builddir
```

Run `amethyst-mod-manager` for the GUI or `amethyst-mod-manager-cli --help` for the CLI from the activated environment. To run directly from the checkout after building Filegraph, use `python src/run_qt.py` or `python src/cli.py --help`.

Filegraph is required for source runs and installed packages. The build script compiles the locked Rust crate in release mode and writes `src/amethyst_filegraph.abi3.so`. Rerun it after updating `native/amethyst_filegraph/`.

If the host has no `cc`, the Filegraph build script can use the KDE 6.11 Flatpak SDK (`org.kde.Sdk//6.11`) when it is installed and Cargo is managed by `rustup`.

### Distro packaging

Build Filegraph for the target system first, then run Meson with the distro’s Python outside the virtual environment.

```bash
meson setup builddir-pkg --prefix=/usr
DESTDIR="$PWD/pkg" meson install -C builddir-pkg
```

If `appstreamcli` is installed when Meson configures the build, run `meson test -C builddir-pkg` to validate the AppStream metainfo.

### Optional LOOT plugin sorting

Plugin sorting requires the `loot` Python module from [libloot](https://github.com/loot/libloot). To build it, use Rust and Cargo 1.89 or newer and a C toolchain that provides `cc`. Run these commands from the Amethyst checkout with the same virtual environment active.

```bash
git clone --branch 0.29.8 --depth 1 https://github.com/loot/libloot.git
python -m pip install 'maturin>=1.8,<2'
(cd libloot/python && maturin develop --release --locked)
```

## Something wrong or missing?

- Bugs and game requests: [open an issue](https://github.com/ChrisDKN/Amethyst-Mod-Manager/issues). Include as much detail as you can - for game requests, describe how modding works for that game.
