![Wrath of the Crafters](nexus/header.png)

# Wrath of the Crafters

Wrath of the Crafters adds Pathfinder item crafting to Pathfinder: Wrath of the Righteous. You can make potions, scrolls, wands, staves, metamagic rods, rings, wondrous items and magic weapons and armor, with the tabletop prices, caster levels, crafting checks and crafting time. The crafting window is built from the game's own screens, and opens from the camp screen.

- Documentation: [docs/tabletop-crafting.md](docs/tabletop-crafting.md)
- Differences from tabletop: [docs/crafting-tabletop-differences.md](docs/crafting-tabletop-differences.md)
- Downloads: [Releases](https://github.com/halgari/wrath-of-the-crafters/releases)

## Status

The latest release is [0.3.1](https://github.com/halgari/wrath-of-the-crafters/releases/tag/v0.3.1), which fixes the mod not starting in Unity Mod Manager when Vortex installed it. It installs through Unity Mod Manager or the game's own mod manager. With Kitchen Sink 0.4.0 or later installed, its guns and butchering axe can be crafted too.

## Installing

Wrath of the Crafters works with Unity Mod Manager and with the game's own mod manager, the Owlcat one. Install it with one of them, not both. Unity Mod Manager is the one most players already use, so use it if you have it.

With Unity Mod Manager:

1. Download the zip from Releases.
2. Open the Unity Mod Manager app and pick Pathfinder: Wrath of the Righteous. If Unity Mod Manager is not in the game yet, set the game folder on its Install tab and press Install. Then go to the Mods tab. Drag the zip onto the window, or press Install Mod and choose the zip. To do it by hand, extract the zip into the Mods folder in the game's folder, so that a `WrathMods.TabletopCrafting` folder with an `Info.json` in it ends up there.
3. Start the game and press Ctrl+F10: the Unity Mod Manager window lists Wrath of the Crafters once it has loaded. Unticking its box, pressing Save and restarting the game turns it off. To remove it, right-click it in the app's Mods tab and choose Uninstall. The mod's settings are in the game's own mod window (Ctrl+M) either way.

With the game's own mod manager:

1. Download the zip from Releases.
2. Extract it into the game's Modifications folder, so that a `WrathMods.TabletopCrafting` folder ends up inside it. On Windows the folder is `%USERPROFILE%\AppData\LocalLow\Owlcat Games\Pathfinder Wrath Of The Righteous\Modifications`. On Linux under Proton it is the same path inside the game's Proton prefix.
3. Turn the mod on in `OwlcatModificationManagerSettings.json`, in the folder above Modifications (`%USERPROFILE%\AppData\LocalLow\Owlcat Games\Pathfinder Wrath Of The Righteous`). The game does not turn new mods on by itself. Create the file if it is not there, with this in it:

   ```json
   {
     "SourceDirectories": [],
     "EnabledModifications": ["WrathMods.TabletopCrafting"]
   }
   ```

   If the file already lists mods, add `"WrathMods.TabletopCrafting"` to the list, separated from the others by a comma. Kitchen Sink is `"WrathMods.KitchenSink"` and Wrath of the Crafters is `"WrathMods.TabletopCrafting"`.
4. Start the game and press Ctrl+M: the mod window lists Wrath of the Crafters once it has loaded. If it is not there, check the file: a JSON mistake stops every mod in it from loading, and a misspelled name is skipped.

If it is installed both ways, only the first copy to start is used and the other does nothing. The game shows a message at the main menu that names both installs. Delete one of the two `WrathMods.TabletopCrafting` folders and the message goes away. To move from one manager to the other, remove the old install first, then install with the new manager. Your settings and saves do not depend on which manager loaded the mod.

If you update by hand, delete the old `WrathMods.TabletopCrafting` folder before unpacking the new one.

Some saves made with the mod won't load without it. Read "Saves and removing the mod" in the documentation before you remove it.

## This repository

The mod's source is not public. This repository holds:

- Releases: the packaged mod.
- `nexus/`: the Nexus Mods page text (`nexus-description.bbcode` to paste, `nexus-description.md` to read) and its images (`header` and `main`, as PNG and WebP; `main-title` has the title on it).
- `nexus/screenshots/`: the screenshots for the Nexus image gallery, with their captions in `nexus/screenshots/README.md`.
- `docs/`: the player documentation.
