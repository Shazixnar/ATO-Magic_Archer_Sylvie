# 2.0.15

Ported to Across the Obelisk 1.8: rebuilt against the 1.8 assembly. `Character.IndirectDamage` gained a
`bool ignoreBlock` parameter, so binaries built for 1.7.x fail to resolve the method at runtime
(`MissingMethodException`, the battle then stalls on turn 1 with no cards drawn). No behaviour changes.
Updated dependencies to Obeliskial Essentials 2.0.5 and Obeliskial Content 1.7.11.

# 2.0.14

Updated dependencies to Obeliskial Essentials 2.0.5 and Obeliskial Content 1.7.9.

Reworked cards: the Electric / Fiery / Frost Shot line and Elemental Ammunitions are gone, replaced by Electric / Fiery / Frost Arrow plus their Target cards; the remaining ranged attack cards and enchantments were re-exported with the current Card Creator.

# 2.0.13

**Elemental Arrows** (Electric / Fiery / Frost) now deal dynamic elemental damage on hit instead of a fixed flat bonus. X equals the target's aura charges multiplied by the matching attack card's multiplier:

- Electric Arrow: 10% / 15% / 20% of target spark charges (Lightning)
- Fiery Arrow: 5% / 10% / 15% of target burn charges (Fire)
- Frost Arrow: 15% / 20% / 25% of target chill charges (Cold)

The damage now uses the game's native enchantment X-damage fields (`DttSpecialValues1` + `AuracurseSetCharges` + `AuraCurseSetted`), so description and damage are both produced by the vanilla engine and stay identical in the hand, discovery and card-detail UIs. The original flat "damage +2 / +1" holder bonus is preserved. The generic Harmony repair that supplies the `itemData`/`target` arguments the vanilla code forgets to pass now lives in Obeliskial Content, so this pattern is available to every enchantment made with ATO-Card-Creator and is no longer tied to this trait mod.

# 2.0.12

Repackaged with the latest build of the DLL. The archive uploaded previously still contained an outdated DLL, so this release simply ships the correct one. Mod content is unchanged.

# 2.0.11

Update for the current game version (2026.11.26).

**Fiery Shots**, **Frost Shots** and **Electric Shots** no longer vanish.

# 2.0.10

Fix a bug.

# 2.0.9

Update for new game version.

# 2.0.8

A little nerf.
**Archer's intuition** now apply 3 sight instead of 5 sight.

# 2.0.7

change some descriptions.

# 2.0.6

Updata for Across the Obelisk version 1.5.0

# 2.0.5

Update for Obeliskial Content v1.1.0.

# 2.0.4

fix the README.md description.

# 2.0.3

fix the bug about **Element Lock** trait effects items incorrectly. Now this trait can't effect with item (I'm sorry that I have no choice).

modify the level 5 trait **Sharp with Hawk** -> **Arrow with Hawk**. Replace the effect of **ignoring the block** to **When you play a \"Ranged Attack\", card put a random \"Ranged Attack\" card in your hand with cost 0 and vanish. (4 times/turn)** (It will gain the warrior's cards. And it's my friends' ask).

nerf yellow and corrupted graduated **Explosive Shot**. It's not repeat now.

# 2.0.2

fix the description of **Powerful Enchantment** about chill.

nerf **Powerful Enchantment**'s lightning damage.

nerf **Enchant Arrows**'s amount of times and **Shots** cards are vanish now. Exchange the increasing damage type about **Arrow** and **shots** cards.

nerf **Electric Target**'s amount of times.

# 2.0.1

fix the bug about blue upgraded **Ice Shot** dosen't apply chill correctly.

nerfed some cards (because they deal too much damage).

# 2.0.0

Traits are redone.

# 1.1.0

redo and add cards. modify some cards' number.

# 1.0.0

Initial release.