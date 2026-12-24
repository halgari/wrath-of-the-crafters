# Wrath of the Crafters

Wrath of the Crafters adds Pathfinder item crafting to Pathfinder: Wrath of the Righteous. You can make potions, scrolls, wands, staves, metamagic rods, rings, wondrous items, magic weapons and armor, and golems, with the tabletop prices, caster levels, crafting checks and crafting time.

At the table, crafting is one of the things my casters do most. They spend downtime and gold on the items the party actually needs instead of waiting for loot. The game has the camp scribe and alchemist and not much else, so I built the rest. The rules come from the Pathfinder SRD and follow it wherever the game can. Where it can't, the documentation lists the difference and the reason.

The crafting window is built from the game's own screens, so it looks like it shipped with the game.

## What you can make

Potions, scrolls and wands of any spell the crafter can cast, at any caster level up to their own, with metamagic feats applied if the raised level still fits. The game has no potion, scroll or wand for 178 of its spells, so the mod adds 233 new ones, made like the game's own.

Staves. Design a staff of up to six spells, each costing 1 to 10 of its 10 charges, priced by the tabletop formula. While it is in your hand its spells are on the action bar. When you rest, a caster can give up a spell slot to put a charge back.

New weapons, armor and shields. Choose the base item, a special material (adamantine, cold iron, mithral, alchemical silver, darkwood or dragonhide), masterwork, the enhancement bonus and special abilities, and get one item, priced as a whole. Mithral and darkwood items weigh half as much.

Upgrades. Raise the bonus on a weapon or armor you already own and add special abilities to it.

Special abilities the game doesn't have: defending, guardian, merciful, seeking, quenching, thawing, grounding, bane against humans, elves, dwarves, gnomes, halflings and elemental outsiders, and for armor invulnerability, greater shadow, improved sonic resistance, poison-resistant, balanced and deathless.

Rings and wondrous items. Buy the published ones (cloaks of resistance, rings of protection, belts, headbands and the rest) at their published prices, or design your own. A custom item can carry ability score bonuses, armor, natural armor, deflection, resistance, skill bonuses, energy resistance, and one spell: at will, 1 to 4 times a day, or always on if the spell allows it. You can name it.

Metamagic rods: lesser, normal and greater.

With Kitchen Sink 0.4.0 or later installed, its pistol, musket, double barreled pistol, double barreled musket, blunderbuss and butchering axe can be made too, from scratch or by enchanting one you own. A crafted gun is still a gun: it reloads and uses its barrels as before.

Golems. With Craft Construct, a caster can build a wood, stone, iron, gold or adamantine golem at the Bestiary's price, cost and caster level. The finished golem joins its creator as a pet on the party bar, takes a name, fights and travels with the party, and keeps the game's golem traits. It heals when the party rests and is gone for good if destroyed. The Crusade workshop can build one too.

Crafted items keep their own name and price everywhere in the game. A Flaming Cold Iron Longsword +2 is called that in your inventory, is worth 20,332 gp, and sells to a vendor at the game's usual rate.

## How it works

Make camp and press the Crafting button on the camp screen. Choose who crafts, then choose the item. The window shows the market price, what you pay, the crafting check and how many days it takes. Click Craft and the project goes on the Projects tab. Projects move forward each time the party rests, at 1 day for each 1,000 gp of the item's price. The finished item goes into your inventory.

## Who crafts

Feats are scarce in Wrath, and nobody wants to spend them on the main party. So there are two ways to get items made.

The Crusade workshop. The Knight Commander's artificers make anything the window can design. They need no feats and meet every requirement. You pay 90% of the market price in Act 2, 75% once Drezen is secured, and 60% in later acts. They work on 1, 2 and then 3 projects at a time.

Characters with item creation feats. Anyone in the party or the reserve can craft what their feats allow, mercenaries included, and pays the tabletop cost to create, which is half the price of the magic part. Each crafter works on one project at a time, so a hired mercenary wizard with Craft Wondrous Item is one more production line. A reserve character keeps working back at the capital.

The feats are Craft Wondrous Item, Craft Magic Arms and Armor, Craft Wand, Forge Ring, Craft Rod, Craft Staff, Craft Construct, Master Craftsman and Cooperative Crafting, plus the game's own Brew Potion and Scribe Scroll. The item creation feats are also wizard bonus feats.

A crafter has to meet the item's requirements. A missing spell adds 5 to the DC, as at the table. The crafting check uses the better of Knowledge (Arcana) and Lore (Religion), and Knowledge (World) for potions, the same skills the game's camp scribe and alchemist use.

## Settings

In the game's mod window (Ctrl+M):

- Crafting takes time: on by default. Turn it off and every project finishes at once.
- Roll crafting checks: off by default, so crafters take 10 and anything they can start, they finish. Turn it on to roll the check when the project finishes. A failed check ruins the project and the gold is gone.
- The four price percentages above (workshop by act, and the feat crafter's share of the magic part).

## Installation

Wrath of the Crafters works with Unity Mod Manager and with the game's own mod manager, the Owlcat one. Install it with one of them, not both. Unity Mod Manager is the one most players already use, so use it if you have it.

**With Unity Mod Manager (recommended)**

1. Download the zip from the Files tab, or from https://github.com/halgari/wrath-of-the-crafters/releases
2. Open the Unity Mod Manager app and pick Pathfinder: Wrath of the Righteous. If Unity Mod Manager is not in the game yet, set the game folder on its Install tab and press Install. Then go to the Mods tab. Drag the zip onto the window, or press Install Mod and choose the zip. To do it by hand, extract the zip into the Mods folder in the game's folder, so that a WrathMods.TabletopCrafting folder with an Info.json in it ends up there.
3. Start the game and press Ctrl+F10: the Unity Mod Manager window lists Wrath of the Crafters once it has loaded. Unticking its box, pressing Save and restarting the game turns it off. To remove it, right-click it in the app's Mods tab and choose Uninstall. The mod's settings are in the game's own mod window (Ctrl+M) either way.

**With the game's own mod manager**

1. Download the zip as above.
2. Extract it into the game's Modifications folder, so that a WrathMods.TabletopCrafting folder ends up inside it. On Windows the folder is %USERPROFILE%\AppData\LocalLow\Owlcat Games\Pathfinder Wrath Of The Righteous\Modifications. On Linux under Proton it is the same path inside the game's Proton prefix.
3. Turn the mod on in OwlcatModificationManagerSettings.json, in the folder above Modifications (%USERPROFILE%\AppData\LocalLow\Owlcat Games\Pathfinder Wrath Of The Righteous). The game does not turn new mods on by itself. Create the file if it is not there, with this in it:

   ```json
   {
     "SourceDirectories": [],
     "EnabledModifications": ["WrathMods.TabletopCrafting"]
   }
   ```

   If the file already lists mods, add "WrathMods.TabletopCrafting" to the list, separated from the others by a comma. Kitchen Sink is "WrathMods.KitchenSink" and Wrath of the Crafters is "WrathMods.TabletopCrafting".
4. Start the game and press Ctrl+M: the mod window lists Wrath of the Crafters once it has loaded. If it is not there, check the file: a JSON mistake stops every mod in it from loading, and a misspelled name is skipped.

**If it is installed both ways**

Only the first copy to start is used, and the other does nothing. The game shows a message at the main menu that names both installs, and Player.log says the same. Delete one of the two WrathMods.TabletopCrafting folders and the message goes away. To move from one manager to the other, remove the old install first, then install with the new manager. Your settings and saves do not depend on which manager loaded the mod.

If you update by hand, delete the old WrathMods.TabletopCrafting folder first. It does not need Kitchen Sink or any other mod; Kitchen Sink only adds its guns and axe to what you can craft. I have not tested it next to other crafting mods, so use one crafting mod at a time.

## Saves and removing the mod

Some of what you craft uses only the game's own content: potions, scrolls and wands of spells the game already has items for, enchanted weapons and armor, and rings and wondrous items with bonus powers. A save with only those loads without the mod. The items then show their base item's name and price but keep their enchantments.

The mod's own content needs the mod. That means the crafting feats, the new potions, scrolls and wands, staves, spells on rings and wondrous items, and the added weapon and armor abilities. A save that holds any of them won't load without the mod. Keep a save from before you installed it.

Dismiss your golems before removing the mod. A golem left in a save without the mod cannot die or be dismissed.

## Differences from tabletop

Some rules can't work in the game as written. There are no Craft skills, no cursed item table, and no oils, and an item can only hold one caster level. The documentation has the full list, with what the mod does instead and why.

## Links

- Documentation: https://github.com/halgari/wrath-of-the-crafters/blob/main/docs/tabletop-crafting.md
- Differences from tabletop: https://github.com/halgari/wrath-of-the-crafters/blob/main/docs/crafting-tabletop-differences.md
- Releases: https://github.com/halgari/wrath-of-the-crafters/releases
