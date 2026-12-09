# Barbed Cave (North Route 17)

## Overview & Mechanics
- **Access:** South entrance from **`Route 17 (10, 50)`** -> spawns at **`Barbed Cave (9, 46)`** facing right (`(8, 46)` dark notch exits back to Route 17 `(10, 50)`).
- **Overworld Floor Spikes (verified T10613 tip monk & T10622):**
  - Tip monk at `(14, 45)` warns: *"Just stepping on these will hurt every Pokémon in your party by a little bit. Unless they're Flying-type or have the Levitate ability, that is!"* (`Orpheus` [Flying/Ground] is immune!)
  - **Verified T10635 party HP math:** Overworld floor spikes deal exactly **`floor(max_HP / 8)` (12.5%)** to every grounded party member (`Caspian -18`, `Shellie -22`, `Electra -15`, `Vulcan -15`, `Ares -15`), and **`0`** to Flying-type `Orpheus`! Avoid ALL tiles with subtle upright pale pebble/barb dots (e.g., `(11, 42)`, `(8..10, 43)`, `(15, 44)`, `(10, 35)`) as well as jagged spike clusters.
- **Fragile Fall-Through Floors (verified T10634):**
  - Pale glossy diagonal-striped floor sheets (`(8..10, 38..42)`, `(8..9, 34..35)`, `(12..15, 34..35)`) are **fall-through floors**! Post-battle vs `Spelunker Slate`, row `(12..15, 35)` cracked into dark pits right behind us.
- **Note on Stairs:** Descending stairs at `(14, 42)` can pause/eat 1 buffered directional press in fast batches (T10617); give a short beat or step to the tile cleanly.

## Trainers
- **`Spelunker Slate` `(15, 36)`** (walks left to `(13, 36)` spotting `y=36`; Singles, defeated T10621–10634, **`+₽1,380` prize + `+₽705` Copper Slash x2 = `+₽2,085`!**):
  - `Gigalith ♀ Lv. 46` (Pure Rock; 2HKO'd by `Caspian` `Copper Slash` x2, dealt 47 dmg back -> `22/144` `Torrent` range; `Electra -> Lv. 45` [skipped `Sucker Punch`]).
  - `Cubizorm ♂ Lv. 46` (crystal serpent; OHKO'd by `Torrent`-boosted `Caspian` `Aqua Tail`; `Shellie -> Lv. 49`).

## Layout Notes (In Progress)
- `(9, 46)`: Entrance from Route 17 `(10, 50)`.
- `(14, 45)`: Friendly tip monk NPC (explains floor spikes).
- `(14, 42)`: Stairs up to small dead-end lookout plateau `(13..16, 38..41)` (note `(12, 39)` is a decorative dark notch from `(13, 39)`, blocked going Left; still inspect from `(11, 39)` side only if needed).
- `(10, 33)`: Stairs heading north above `Spelunker Slate`'s room (avoid pale barbs at `(10, 35)` by walking `(12,36) -> (11,36) -> (11,35) -> (11,34) -> (10,34) -> (10,33)`!).
