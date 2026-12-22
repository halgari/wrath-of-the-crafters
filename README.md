![Wrath of the Crafters](nexus/header.png)

# Wrath of the Crafters

Wrath of the Crafters adds Pathfinder item crafting to Pathfinder: Wrath of the Righteous. You can make potions, scrolls, wands, staves, metamagic rods, rings, wondrous items and magic weapons and armor, with the tabletop prices, caster levels, crafting checks and crafting time. The crafting window is built from the game's own screens, and opens from the camp screen.

- Documentation: [docs/tabletop-crafting.md](docs/tabletop-crafting.md)
- Differences from tabletop: [docs/crafting-tabletop-differences.md](docs/crafting-tabletop-differences.md)
- Downloads: [Releases](https://github.com/halgari/wrath-of-the-crafters/releases)

## Status

The latest release is [0.1.2](https://github.com/halgari/wrath-of-the-crafters/releases/tag/v0.1.2). With Kitchen Sink 0.4.0 or later installed, its guns and butchering axe can be crafted too.

## Installing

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

If you update by hand, delete the old `WrathMods.TabletopCrafting` folder before unpacking the new one.

Some saves made with the mod won't load without it. Read "Saves and removing the mod" in the documentation before you remove it.

## This repository

The mod's source is not public. This repository holds:

- Releases: the packaged mod.
- `nexus/`: the Nexus Mods page text (`nexus-description.bbcode` to paste, `nexus-description.md` to read) and its images (`header` and `main`, as PNG and WebP; `main-title` has the title on it).
- `nexus/screenshots/`: the screenshots for the Nexus image gallery, with their captions in `nexus/screenshots/README.md`.
- `docs/`: the player documentation.
