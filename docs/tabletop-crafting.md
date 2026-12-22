# Wrath of the Crafters

Wrath of the Crafters adds Pathfinder item crafting to Pathfinder: Wrath of the Righteous. You can make potions, scrolls,
wands, staves, metamagic rods, rings, wondrous items, magic arms and armor and golems, with the tabletop prices, caster
levels, crafting checks and crafting time. The crafting window is built from the game's own screens.

Differences from tabletop, with the reason for each: [crafting-tabletop-differences.md](crafting-tabletop-differences.md).

Contents:

1. Opening the crafting window
2. Who crafts
3. Prices
4. Checks and time
5. Potions, scrolls and wands
6. Staves
7. Arms and armor
8. Rings and wondrous items
9. Metamagic rods
10. Golems
11. Item creation feats
12. Mod settings
13. Saves and removing the mod

## 1. Opening the crafting window

Make camp. The camp screen has a Crafting button on a tab below its close button, at the right edge of the page; click
it. The window has six tabs: Potions; Scrolls, wands, staves; Arms and armor; Wondrous items, rings; Constructs;
Projects. The
left column picks the crafter, the middle column lists what that crafter can make (search, slot filter and sort at the
top), and the right column shows the price, requirements and check for the selected item. Craft asks for confirmation
and takes the gold.

## 2. Who crafts

The Crusade workshop. The Knight Commander's artificers make any item the window can design. They need no feat, meet
every requirement and roll no check. They work on 1 project at a time in Act 2, 2 once Drezen is secured, and 3 in
later acts.

A character with an item creation feat. Any member of the party or the reserve, mercenaries included, can craft the
items their feats allow. A reserve character keeps working at the capital. Each crafter works on one project at a
time, so hired mercenaries with crafting feats are extra production lanes.

A crafter must meet the item's requirements. A missing spell or other requirement adds 5 to the DC, as in the
tabletop; the item creation feat, and for staves caster level 11, cannot be skipped.

Caster level. For potions, scrolls, wands, staves and spell powers, the crafter picks the caster level, from the
spell's minimum up to their own. A published ring, wondrous item or rod has its listed caster level, which is not a
requirement in itself: a caster level 12 crafter can make a caster level 17 metamagic rod, at DC 22. Where the item
names a creator caster level (cloak of resistance +3: caster level 9), that is a requirement and also the item's caster
level. Magic arms and armor need a creator of the item's caster level, the higher of 3 x the enhancement bonus and the
special abilities' caster levels (light fortification armor: caster level 13). A missing caster level is a missing
requirement: +5 to the DC.

Plain items with no magic (a masterwork longsword, an adamantine longsword +0, a mithral breastplate) need no feat
and no check. Any crafter can make them.

## 3. Prices

The window shows each item's market price, the tabletop crafting cost and what you pay.

| Crafter | You pay |
|---|---|
| Crusade workshop, Act 2 | 90% of the market price |
| Crusade workshop, once Drezen is secured | 75% |
| Crusade workshop, later acts | 60% |
| Crafter with the feat | 50% of the magic part, plus the full price of the base item, masterwork, special material and costly material components (the tabletop cost to create) |

All four percentages are mod settings. Prices follow the tabletop formulas: spell level x caster level x 50 gp for
potions, 25 gp for scrolls, 750 gp for wands; bonus squared x 2,000 gp for weapons and 1,000 gp for armor; the
magic item estimation table for rings and wondrous items, with +50% for each additional power on a slotted item and
x2 for slotless items. Published items cost their published price.

Crafted items show their own name and price everywhere in the game: "Flaming Cold Iron Longsword +2" is worth 20,332
gp and sells to a vendor at the game's usual rate.

## 4. Checks and time

The crafting check uses the better of Knowledge (Arcana) and Lore (Religion), and Knowledge (World) also counts for
potions, as the game's own camp scribe and alchemist do. The DC is 5 + the item's caster level, +5 for each missing
requirement.

With Roll crafting checks off (the default), crafters take 10: an item whose DC is above 10 + the crafter's bonus
cannot be started, and every started item succeeds. With it on, the check is rolled when the project finishes. A
failure ruins the project: no item, no refund.

Crafting takes 1 day for each 1,000 gp of the item's base price, at least 1 day per item. Projects advance when the
party rests in camp: each rest moves every working project forward by the days the rest takes. The Projects tab
shows progress and lets you pause or cancel a project; cancelling refunds the gold. With Crafting takes time
off, projects finish at once.

## 5. Potions, scrolls and wands

A crafter lists the spells they can cast that fit the item: potions take spells of 3rd level or lower that target
creatures (not personal range, not areas, not rays or other spells with an effect instead of a target, not spells that
only target enemies); wands take spells of 4th level or
lower; scrolls take any spell. Pick the caster level and the quantity. A crafter with a metamagic feat can apply it,
and several metamagic feats can be combined, if the raised spell level still fits the item and the crafter can cast
that level.

Items for spells the game already has an item for use the game's item. For the 178 spells the game has no item for,
the mod adds 233 potions, scrolls and wands, made like the game's own.

## 6. Staves

New staff (Craft Staff, caster level 11) designs a staff of up to 6 spells. Each spell costs 1 to 10 charges per
use; the staff has 10 charges. The price follows the tabletop formula: the highest-level spell at full price, the
next at 75%, the rest at 50%, divided by the charges each spell costs.

A staff is a quarterstaff. While it is in your active hand, its spells are on the action bar. You cast at the staff's
caster level or your own, whichever is higher, with your own ability score for the save DC. A spell not on your list
needs Use Magic Device. When the party rests, a caster who has one of the staff's spells on their list can give up a
spell slot of the staff's highest spell level to restore one charge; a staff regains at most one charge per day and a
caster recharges at most one staff per day.

## 7. Arms and armor

New weapon, New armor and New shield make an item from scratch: base item type, special material (adamantine, cold
iron, mithral, alchemical silver, darkwood, dragonhide), masterwork, enhancement bonus and special abilities, priced
together and delivered as one item. A special material can only be chosen for a new item, not added to one you own.

An owned weapon, armor or shield can be enchanted or upgraded: raise an enhancement bonus the mod added (you pay the
difference) and add special abilities. Masterwork can be added to an owned item. An enhancement bonus the item came
with cannot be removed, so such an item keeps it.

Special abilities need at least a +1 enhancement bonus; picking one raises the enhancement to +1. The total of
enhancement and bonus-priced abilities cannot exceed +10. Each ability's required spell shows green when the crafter
has it and red when not. A long list has a search field in its header; abilities already
checked stay listed while you search. Besides the abilities the game already has, the mod adds defending, guardian, merciful,
seeking, quenching, thawing, grounding, human, elf, dwarf, gnome, halfling and elemental outsider bane, and the armor
abilities invulnerability, greater shadow, improved sonic resistance, poison-resistant, balanced and deathless.

Mithral and darkwood items weigh half as much.

With Kitchen Sink 0.4.0 or later installed, New weapon also offers its pistol, musket, double barreled pistol, double
barreled musket, blunderbuss and butchering axe, and owned ones can be enchanted. A gun takes adamantine, cold iron,
mithral or alchemical silver (not darkwood) and ranged abilities only. It keeps working as a gun, and a gun that is
broken or has a fired barrel can still be enchanted.

## 8. Rings and wondrous items

The tab lists the published items the game has (cloaks of resistance, rings of protection, belts and headbands,
amulets of natural armor, bracers of armor and others) at their published prices.

Custom item designs a ring or wondrous item: pick a slot and a plain base item, or an item you own, then add powers.
Bonus powers: ability scores, armor, natural armor, deflection, resistance, competence on a skill, energy resistance.
Spell powers: a spell the crafter can cast, picked in the spell picker, usable at will (command word or use
activated), 1 to 4 times per day, or continuously where the spell allows. Uses per day come back when you rest. You can
give the item a name. One item holds one spell power. A continuous effect that ends while the item is worn (an
invisible wearer attacks) comes back when the wearer leaves combat.

## 9. Metamagic rods

Lesser, normal and greater rods of the metamagic feats the game has rods for, at their published prices, with Craft
Rod.

## 10. Golems

Craft Construct makes the wood, stone, iron, gold and adamantine golems on the Constructs tab. Each golem is the
game's own golem, with its statistics, attacks and immunities. The tab lists each golem's price, caster level,
requirements, check and cost from its Bestiary construction entry; the tooltip quotes the entry.

| Golem | Price | Cost | Caster level | DC | Days | Source |
|---|---|---|---|---|---|---|
| Wood golem | 19,300 gp | 9,800 gp | 12 | 17 | 20 | Bestiary |
| Stone golem | 105,000 gp | 55,000 gp | 14 | 19 | 105 | Bestiary |
| Iron golem | 150,000 gp | 80,000 gp | 16 | 21 | 150 | Bestiary |
| Gold golem | 220,000 gp | 122,500 gp | 18 | 25 | 220 | Bestiary 6 |
| Adamantine golem | 600,000 gp | 350,000 gp | 20 | 35 | 600 | Bestiary 2 |

The cost is half the price of the magic plus the full price of the body's materials. Making a golem takes 1 day for
each 1,000 gp of its price. The caster level is a requirement of the creator. Each spell or caster level the crafter
lacks adds 5 to the DC; geas/quest, limited wish, wish, polymorph any object, alarm, animate objects, symbol of
stunning, crushing fist and antimagic field are not in the game, so they always add 5. The check is the crafting check
with Knowledge (World) counting, as for potions, for the construction entry's Craft skill.

When the project finishes, the golem appears next to its creator and the game asks for its name. It follows its
creator as a pet, on the party bar, into the reserve and back. A golem made by the Crusade workshop follows the main
character. A golem heals when the party rests; cure spells do not heal it, as for the game's own golems. A golem that
is destroyed is gone for good. If its creator leaves the party for good, the golem follows the main character. The Projects tab lists your golems with their creator and hit points; Dismiss sends one
away for good.

A golem is a pet, so it does not count against the party size. Several golems can follow one creator.

## 11. Item creation feats

The game's Brew Potion and Scribe Scroll, and the mod's Craft Wondrous Item (caster level 3), Craft Magic Arms and
Armor (5), Craft Wand (5), Forge Ring (7), Craft Rod (9), Craft Staff (11), Craft Construct (5, with Craft Magic Arms
and Armor and Craft Wondrous Item), Master Craftsman and Cooperative Crafting.
They are in the regular feat list, and the item creation feats are also wizard bonus feats. Master Craftsman needs 5
ranks in Knowledge (World), which stands in for a Craft skill. It gives +2 on crafting checks, and for wondrous
items and arms and armor the crafter's Knowledge (World) ranks count as caster level. Cooperative Crafting gives +2 on
the check and halves the time, when the crafter has it or when a party member who has it and the item's creation feat
is free to help.

## 12. Mod settings

In the game's mod window (Ctrl+M):

| Setting | Default |
|---|---|
| Crafting takes time | On |
| Roll crafting checks | Off |
| Crusade workshop, Act 2 | 90 |
| Crusade workshop, Drezen secured | 75 |
| Crusade workshop, later acts | 60 |
| Crafter with the feat (magic part) | 50 |

## 13. Saves and removing the mod

Potions, scrolls and wands of spells the game has items for, enchanted weapons and armor, and rings and wondrous items
with bonus powers use only the game's own content. The project queue is kept inside the save as plain text. A save
with only these loads without the mod; crafted items then show their base item's name and price but keep their
enchantments.

The mod's own content (the crafting feats, generated potions, scrolls and wands, staves, spell powers on rings and
wondrous items, and the added weapon and armor abilities) needs the mod: a save that holds any of it does not load
without the mod.

A golem is the game's own unit, kept as a pet of its creator. Without the mod a golem stays with its creator, cannot be
dismissed, and gets up after a fight like an animal companion. Dismiss your golems before removing the mod.

The mod is one folder, `WrathMods.TabletopCrafting`, in the game's `Modifications` folder. Its rules tables, icons and
text are inside its dll, so the folder holds only the manifest, the settings, `Assemblies/TabletopCrafting.dll` and
the empty `Bundles/` and `Blueprints/`. When updating from 0.1.1 or older, delete the old folder first: its `Data/`,
`Icons/`, `Localization/` and `Blueprints/*.patch.json` are no longer used (the mod ignores them and says so in its log).
