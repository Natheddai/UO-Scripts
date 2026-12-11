# What goes where: loot sorting for the farm loop

**Confirmed by Sir, 11 Dec 2026.** Sir's answers:
- The bank takes whatever is left in the loot bag.
- Spell scrolls and reagents: not kept.
- Arcane Scrolls: bank.
- Arcane Essence: bank.
- Plain (non-magic) weapons and armor: never pick them up; if one is picked up, drop it.

## The idea: the bank is the last stop

The Outlands wiki splits creature loot into three tiers: regular, special and rare
(https://wiki.uooutlands.com/Rare_Loot, edited 14 Dec 2023). Listing every rare item by name
would be long and would go out of date. So the stages run in a fixed order, each one takes
its own kind of item, and **whatever is still in the loot bag at the end is "actual loot"**,
which goes to the Distribution Chest and on to the bank.

That needs one thing from Sir: loot is picked up into one loot bag, kept apart from the
keeper pouch and the supplies.

## Stages, in order

| # | Where | Stage | Takes |
|---|-------|-------|-------|
| 1 | Out farming | Break down (Jase recycle script) | Identified magic weapons, armor, shields, arcane staves, spellbooks, instruments below Sir's keep levels. Turned into Arcane Essence. |
| 2 | Out farming | Keeper pouch (trapped, inside a plain pouch) | Magic items at or above Sir's keep levels |
| 3 | Guild house | Repair bench | Repairs everything worn and carried (the vault only takes fully repaired items) |
| 4 | Guild house | Magic Item Vault | The keepers: identified, repaired, undyed magic weapons, armor, shields, spellbooks, instruments |
| 5 | Guild house | Bank Deposit Safe | Gold, bank checks, doubloons, Prevalia coins |
| 6 | Guild house | Storage shelf restock + resupply | Supplies: bandages, potions, arrows and bolts |
| - | Anywhere | Not kept (Sir) | Reagents and spell scrolls; plain (non-magic) weapons and armor. Not picked up; if picked up, dropped, never banked |
| 7 | Guild house | Distribution Chest, "Always Send Items to Bank" | Everything left in the loot bag (list below) |

Sources: Magic Item Vault, Bank Deposit Safe, Storage Shelf and Distribution Chest pages on
wiki.uooutlands.com (see NOTES.md); Arcane Essence and Recycling pages.

## "Actual loot": what reaches stage 7

From the Rare Loot page's three tiers, minus what the earlier stages take.

Regular loot
- Gems
- Treasure Maps
- Resource Maps

Special loot
- Research Materials
- Skill Mastery Scrolls
- Aspect Cores
- Aspect Distillations and Phylacteries
- Arcane Runes
- Arcane Scrolls
- Plant Seeds
- Plant Chemicals

Rare loot
- Mastercrafting Diagrams
- Skill Mastery Orbs
- Collectable Cards
- Dungeon Lanterns
- Rare Cloth
- Rare Footwear
- Dyeable Carpet Tiles and Carpet Dye
- Spell Hue Deeds
- Dyes (accessory, backpack, facial hair, furniture, hair, headwear, mastery chain, runebook)

Also seen on Sir's Distribution Chest menu (page 1 of 4 of "Item Types to Split"): Arcane
Essence, Arcane Scroll, Arcane Rune, Aspect Items, Colonial Mark, Doubloons. Pages 2 to 4 not
seen yet; they would list more item names.

## Sir's decisions

1. **Arcane Essence**: bank it (Sir, 11 Dec) through the Distribution Chest; the safe won't take it.
   Essence lands in the backpack, not the loot bag (Arcane Essence wiki), so stage 7 also moves
   essence (12686, hue 2609) from the backpack.
2. **Plain (non-magic) weapons and armor**: never picked up; if one is, drop it (Sir, 11 Dec).
3. ~~Reagents and spell scrolls~~: settled, Sir doesn't keep them. Arcane Scrolls
   go to the bank (Sir, 11 Dec).
4. **Resources** (ingots, boards, leather, feathers): bank by default (Sir: bank the rest). A
   Resource Stockpile is an option (Owners and Co-Owners only, https://wiki.uooutlands.com/Resource_Stockpile,
   edited 6 Jun 2023). Lord Glacier's script sends gems there too.
5. **Colonial Marks**: bank (Sir: bank the rest). No wiki page found on what they're for.

## Unconfirmed

- What shelf restock takes from the backpack: only shelf supplies, or loot too.
- Which bag Sir loots into today.
- The Distribution Chest won't send trapped containers (wiki), so the keeper pouch can't be
  sent by mistake. Good, but it also means loot inside a trapped pouch stays behind.
- Graphic ids: the sources give names, not ids, apart from doubloons 2539 (Glacier's script)
  and Arcane Essence 12686 hue 2609 (Jase's script). With the catch-all design, stage 7 needs
  no id list at all.

## Sources

- https://wiki.uooutlands.com/Rare_Loot (loot tiers, edited 14 Dec 2023)
- https://wiki.uooutlands.com/Distribution_Chest (edited 10 Mar 2026)
- https://wiki.uooutlands.com/Storage_Shelf (edited 16 Jul 2026)
- https://wiki.uooutlands.com/Resource_Stockpile (edited 6 Jun 2023)
- https://wiki.uooutlands.com/Aspect_Item_Tome (cores, extracts, distillations, phylacteries; edited 2 Jun 2026)
- https://wiki.uooutlands.com/Arcane_Scroll (edited 9 Apr 2026)
- https://wiki.uooutlands.com/Fortune_Aspect (more gold, doubloons and loot items; edited 6 Nov 2026)
- Lord Glacier's Dexxer Auto Pilot 2.2.5: drop-off order safe, stockpile, repair, recycler, loot chest, tomes, shelf
