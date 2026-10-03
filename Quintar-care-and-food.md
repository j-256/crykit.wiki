# Quintar care and food

These mechanics were inspected in the Windows PC version of Crystal Project 1.6.9. The food and monster loot records were checked against both the Vanilla and Chaos overrides, which preserve the results below. Nintendo Switch versions, mods, and randomized item or encounter placements are outside this verification.

## Understanding the stats

Each stat uses a 0-100 scale:

- **Fullness:** higher means less hungry
- **Happiness:** higher means happier
- **Tiredness:** lower means more rested

The displayed status is a summary of these conditions. It does not expose their exact values.

## Food effects

The rows follow the game's item sort order. Changes are per item eaten, and happiness gains stop at 100.

| Food | Fullness gain | Happiness gain | Tiredness change | Will eat only when |
|---|---|---|---|---|
| Quintar Grass | +5, capped at 80 | +2 | None | Fullness <80 |
| Quintar Wheat | +10, capped at 100 | None | None | Fullness <100 |
| Quintar Berries | +2, capped at 70 | +10 | None | Fullness <70 |
| Quintar Cheese | Fills to 100 | None | Removes up to 55, stopping at 9 | Fullness <80 |
| Quintar Cookie | +5, capped at 60 | Raises to 100 | None | Fullness <60 |

**One cookie completely restores happiness, provided the Quintar accepts it.** A Quintar at 60 fullness or higher refuses a cookie even when its happiness is low. Feed the cookie before filling it with wheat or cheese.

The fullness caps also limit the gain near each cap. For example, grass at 78 fullness adds only 2 fullness. Cheese does not change tiredness already at 9 or below; it never raises tiredness to 9.

## Changes over time

Elapsed playtime lowers all three stats for hatched Quintars. This restores tiredness while also making the Quintar hungrier and slowly reducing happiness.

| Stat | Rate before whole-point rounding | Time for a 1-point decrease |
|---|---|---|
| Fullness | 0.05 points per second | 20 seconds |
| Happiness | 0.001 points per second | 16 minutes 40 seconds |
| Tiredness | 0.025 points per second | 40 seconds |

The game applies these changes at a Quintar check-in, using elapsed playtime since the previous check-in. Quintar NPC actions check in every present Quintar, not just the selected one. Unhatched eggs are exempt from the stat changes.

Each decrease rounds down independently to whole points, and the check-in resets the timestamp. Fractions do not carry forward. For example, checking in after 30 seconds removes 1 fullness but no happiness or tiredness. Repeated short check-ins can therefore discard fractional changes. These timers use the save's playtime; time spent with the game closed does not count.

## Race effects

Every recorded race result removes 30 fullness and adds 15 tiredness. Happiness depends on the finishing position:

| Finish | Fullness change | Happiness change | Tiredness change |
|---|---|---|---|
| 1st | -30 | +20 | +15 |
| 2nd | -30 | +5 | +15 |
| 3rd | -30 | -2 | +15 |
| 4th | -30 | -10 | +15 |

These changes stop at the 0-100 stat bounds. The happiness reward for first place also applies to repeat wins; the distinct-track win record is a separate part of the race result.

## Mating effects

Successful mating affects both parents:

| Stat | Change for each parent |
|---|---|
| Fullness | None |
| Happiness | May increase according to the partner's type and nature |
| Tiredness | +90, or +50 for a Fiendish parent; capped at 100 |

Each parent gains **10 happiness per step its partner is above it in the game's type order**, plus **10 happiness per step its partner is above it in the nature order**. The two bonuses add together and stop at 100 happiness. A partner lower in either order causes no happiness loss.

- **Type order:** Red -> Blue -> Desert -> River -> Highland -> Black -> Aqua -> Golden
- **Nature order:** Fiendish -> Brutish -> Woke -> Fancy -> Trusty

These are the internal orders used by the bonus calculation, not ratings of racing performance. Aqua is the displayed name for the internally named White type.

For example, mating a Red Woke Quintar with a River Trusty Quintar gives the Red parent +30 happiness for the type difference and +20 for the nature difference, for a total of +50 before the cap. The River parent receives no happiness bonus from that pairing.

## What "Happy!" means

**"Happy!" does not mean 100 happiness.** It means the Quintar passes its own condition checks for mating.

| Quintar | Minimum happiness | Minimum fullness | Required tiredness |
|---|---|---|---|
| Red, Blue, River, or Golden; any non-Fiendish nature | 50 | 20 | <50 |
| Desert or Highland; any non-Fiendish nature | 70 | 30 | <30 |
| Black or Aqua; any non-Fiendish nature | 90 | 50 | <10 |
| Any type with Fiendish nature | No requirement | No requirement | No requirement |

Fiendish Quintars bypass the condition checks and always produce the "Happy!" status. A non-Fiendish Red Quintar can display "Happy!" with only 50 happiness if its fullness and tiredness also meet the requirements.

The inspected code has preliminary, lower thresholds for Brutish nature, but then continues through the type checks and the common checks. Those preliminary checks do not relax the effective requirements in this table.

The status does not establish partner compatibility or the partner's required distinct-track wins. Those are separate mating checks. It also does not confirm that fullness, happiness, or rest is at its maximum.

## Food dropped by monsters

**Woke Egg is the only monster with Quintar food in its ordinary drop table.**

| Monster | Database area | Food dropped | Base drop chance |
|---|---|---|---|
| Woke Egg | Quintar Reserve | Quintar Grass | 30% |
| Woke Egg | Quintar Reserve | Quintar Wheat | 20% |

The drops use separate rolls per Woke Egg. Both foods can drop from the same monster. These are base rates before drop bonuses. Quintar Berries, Cheese, and Cookies have no monster drops in the inspected base-game and mode records.

## Food stolen from monsters

**Cookies can be stolen from wild Woke and Trusty Quintars, and from the boss Buttermint.** Grass also appears in some wild Quintar steal tables.

| Monster | Level | Database area | Food | Chance the monster carries it | Base steal chance when carried |
|---|---|---|---|---|---|
| Woke Quintar | 54 | Quintar Reserve | Quintar Cookie | 50% | 30% |
| Woke Quintar | 63 | Overpass | Quintar Cookie | 50% | 30% |
| Trusty Quintar | 60 | Overpass | Quintar Cookie | 80% | 50% |
| Buttermint | 60 | Rolling Quintar Fields | Quintar Cookie | 100% | 80% |
| Fiendish Quintar | 51 | Overpass | Quintar Grass | 100% | 100% |
| Brutish Quintar | 52 | Overpass | Quintar Grass | 100% | 100% |

**Availability and steal success are different rolls.** The game first decides whether the monster carries the item when setting up its steal list. A steal attempt then uses the listed base steal chance, adjusted by the thief's steal modifiers and applicable failed-attempt luck adjustments. Repeated attempts do not turn an absent item into a carried item.

Areas are the monster database's location labels, not a complete spawning or farming route. The database contains distinct records with the same monster name. The Trusty Quintar row covers records 304 and 317, which agree on the level, area, and cookie steal values. The Woke Quintar rows cover records 179 and 318. Buttermint is record 214, Woke Egg is 223, and the grass-stealing Fiendish and Brutish Quintars are 315 and 316. Lower-level monsters sharing the Fiendish and Brutish names have different steal items.

No Quintar Wheat, Berries, or Cheese appears in the inspected monster steal tables. These food acquisitions are unchanged by the Vanilla and Chaos monster overrides.

## Sources and verification

Verified on 2026-10-03 from a maintainer-owned Windows PC 1.6.9 installation. The installed executable and database fingerprints were checked against the retained source evidence. This page summarizes the mechanics without reproducing decompiled game source.

| Topic | Game source locator |
|---|---|
| Food classification | `Sang.SangData.HItem.IsQuintarFood` |
| Food effects and refusal thresholds | `Sang.PartyData.CQuest.FeedQuintar` |
| Status and condition requirements | `Sang.PartyData.CQuest.GetQuintarStatusText` and `CanQuintarMate` |
| Race effects | `Sang.PartyData.CQuest.QuintarPostRace` |
| Mating effects | `Sang.PartyData.CQuest.QuintarPostMate` |
| Time changes and rounding | `Sang.PartyData.CQuest.QuintarCheckin` |
| Check-in call sites | `Sang.Field.EntityAction.EntityAction`, `MyQuintar` NPC action |
| Playtime tracking | `Sang.PartyData.Party.GetCurrentPlayTime` and save-load timestamp initialization |
| Item names and IDs | `Content/Database/item.dat`, IDs 157 and 202-205 |
| Monster drops, steals, and areas | `Content/Database/monster.dat` and `biome.dat` |
| Vanilla and Chaos overrides | `Content/Database/patch.dat` |
| Steal availability and success | `Sang.Battle.BattlerMonster.SetupLootSteals`, `RollResolver.ResolveHasStealableItem`, `RollResolver.ResolveSteal`, and `Calculator.CalculateStealChance` |

The public [native gameplay snapshot](https://github.com/j-256/crykit/blob/main/src/catalog/native-game-data.json) retains the database records, platform/version metadata, and source fingerprints. See [catalog sources](https://github.com/j-256/crykit/blob/main/docs/catalog-sources.md) for the snapshot's provenance and scope.

Inspected executable SHA-256: `36f7d413160a4deee36b47fc6ac534e87cadb6f23f57337d4630ec99cedb14e6`.
