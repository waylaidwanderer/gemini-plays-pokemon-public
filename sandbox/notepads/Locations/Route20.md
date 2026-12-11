# Route 20 (Deep Glacier Valley)

## Overview & Entry
- Seamless exit west from alpine **Route 19** via 1-way vertical west ledge `(14, 12)` -> **Route 20 `(46, 29)`**.
- Signpost `(44, 24)`: `"- Route 20 - Deep Glacier Valley"`.
- Weather: permanent overworld & battle **Hail** (wild battle flee timing needs **`sleep 5800`** after `"Wild X appeared!"` to clear the Hail banner before `Down, Right, A`, verified T12557; `4200ms` gets eaten T12546).
- Decorative small diagonal **blue snow-flowers** & **yellow clover clumps** are walkable scenery (verified T12564).

## Spatial Mechanics & Verified Quirks
- **Thin pale-blue horizontal snow bluffs** (e.g., `y=19.5` across `x=28..37`) block stepping `Up` directly (verified T12107/T12109).
- **1-tile pale vertical stone ramps/stairs** through cliff edges act as diagonal elevation shifts (`\` shifts `y+1` when moving `Right`, e.g. `(26, 49)` -> `(27, 50)` verified T12184; `/` shifts `y-1` when moving `Right`, e.g. `(35, 74)` -> `(36, 73)` verified T12198). You cannot move `Up`/`Down` while standing ON an east-west diagonal stair tile (step off `Left`/`Right` first; verified T12217).
- **`Cut` Overworld Timing & Scripting:** Permanent `HM01 Cut` auto-triggers with 1 `A` press on snowy diamond `Cut` shrubs, taking ~1.8–2.0s to finish animating before accepting movement (T12210–T12211). Batch directional moves into single `press_buttons` arrays rather than 1-button `mgba.get_coordinates()` loops (~5s settle overhead/call caused 120s timeout on T12214).
- **Wide diagonal silver staircases** shift elevation continuously tile-by-tile (`/` shifts `y-1` per `Right`, `y+1` per `Left`).
- **1-tile double horizontal stone stairs** (e.g., East-Glacier Sage stairs `y=123, 121, 114, 107`): consume **`+1` extra directional press per stair tile** when batching `Up`/`Down` (verified T12780, T12783, T12795: 22 tiles + 4 stairs = 26 exact `Up` presses!).
- **Grand North Staircase `(24..25, 0..3)`:** Reached base `(24, 5)` on T12117 & re-tested T12541–T12542 (walking `Up`, pressing `A`, and full-speed `Bicycle` dash all blocked with no prompt) — confirmed **2-tile dark curved 1-way jump-down ledge `(24..25, 4)`** (likely exit drop shortcut from north).
- **Broken Highway Overpass `(21..24, 9..17)`:** Walking `Up` between the concrete pillars at `(23, 18)` passes *under* the overpass (`(23, 13)`, verified T12536), ending at the solid horizontal cliff wall `y=12`.
- **Pickable Cyan `Shoal Salt`-style Shard Mounds (HUGE DISCOVERY, T12192–T12193!):** Glowing pale-cyan crystalline snow rocks blocking the narrow tree gap at **`(26, 67)`** are **collectible item tiles**, NOT decorative rocks or Rock Smash boulders! Pressing `A` on `(26, 67)` picked up a **`Green Shard`** (Items pocket) and cleared the passage straight east! They **respawn** on map reload (verified T12570: `(26, 67)` regrew!).

## Main Path Traveled (High-Level)
1. **NE Entry -> Upper Highway & Ramparts:** `(46, 29)` -> east diagonal stairs `(32, 28) -> (26, 30)` -> ruined asphalt highway `x=22..24` -> overpass `(23, 18)` -> east plateau stairs `(27, 18..19) -> (32, 18)` -> north stairs `(36, 10) -> (36, 9)` -> upper west stairs `(29, 7..8) -> (27, 6)` -> grand north stairs blocked at `(24, 5)`.
2. **West Terraces (`x=12`, 100% enclosed `x=1..19, y=1..55`, verified T12548–T12561):** West to `(12, 5)`, balcony `(11, 6)` -> **`Snowball`** `(9, 6)` (dead-end: boulder `(9..10, 9..10)`, pine `(8, 11)`, cliff `x=7`, verified T12549); descended west staircase corridor `x=12, y=13 -> 51` past **Boarder Slopez** `(13, 16)` (cliffs `x=7..8` & `x=16..17` solid, south cliff `y=52` sealed; exit east at `(19, 49..50)`).
3. **Lower Central -> SW Grass -> SE Grand Glacier Stairs:**
   - Crossed west stair `(19, 49)` -> shifts `Up` 1 to `(22, 48)` (T12562) past **Ace Trainer Ahmad** `(23, 48)`.
   - Crossed east stair `(26, 49) -> (27, 50)` (T12184/T12563) -> **Lower-East Terrace `(30..39, 49..60)`** is enclosed east (`x=39..40`) and south (`y=60..61`), housing a symmetrical 8-pine clearing with a **`rock with an odd indent`** at **`(35, 55)`** (no item prompt yet, T12566 — future socket/sidequest/legendary landmark!).
   - Descended SW diagonal stair `/` `(25, 56..57) -> (23, 58)` (T12186) -> looped through tall grass around big pine trees to **`(28, 62)` `Max Potion`** (T12189).
   - South to `(24, 67)` (unvisited SW tall-grass opening at `x=19..22, y=70+`); picked up **`Green Shard`** blocking `(26, 67)` (T12192–T12193; two adjacent uncollected mounds remain at **`(27, 66)`** and **`(27, 68)`**!).
   - Headed east & south to fork **`(32, 74)`**:
     - South gap `(33, 78)` hits a dead-end snow boulder at `(33, 81)` (T12197).
     - East ramp `(35, 74) -> (36, 73)` (T12198) reaches a **7-tier grand diagonal silver staircase `/` `(39, 73) -> (45, 66)`** (climbed T12199–T12200).
     - *(Also note: from `(36, 73)`, an unvisited **south horizontal staircase** lies directly below at **`(35..36, 82)`**!)*
4. **Secret East Cliff (`Route 20 (47, 66)` -> seamless map `(0, 22)`, gentle snow, T12201–T12215):** Switchback stone stairs `(9..10, 21)` & `(1..2, 16)` climb to a secluded dead-end clearing (**"Cuttable Garden"** joke NPC at `(10, 7)`) holding a **`Lucky Egg`** at **`(9, 9)`** behind snowy `Cut` bushes (collected T12209!). South ledge `(2..8, 26)` is enclosed by stone cliffs (verified T12214–T12215).

## Trainers Defeated
- **Boarder Slopez** `(12, 12)` (T12139, `+₽2,226`): `Primeape ♀ Lv. 54` (`Stomping Tantrum`, `Thrash`), `Lumitorto ♀ Lv. 53` (`Protect`, Hail `Blizzard`).
- **Ace Trainer Ahmad** `(23, 48)` (T12180, `+₽4,032`, **PokéNav registered T12183!**): `Ithaquil ♂ Lv. 57` (weak to Water), `Sunflora ♂ Lv. 55` (Grass/Psychic, `Psychic`), `Tangela ♀ Lv. 56` (`Sleep Powder`, `Sunny Day`), `Uvbeard ♀ Lv. 54` (Fire).
- **Ace Trainer Tessa** `(19, 73)` (T12603, `+₽4,104` w/ Amulet Coin, 0 items, PokéNav registration): `Elemink ♀ Lv. 57` (Terrain-Castform, `TerrainPulse`, `Psychic Terrain` -> Psychic form), `Vinccino ♂ Lv. 57` (`Bulldoze`, `Bullet Seed`), `Rockem Lv. 56` (Ice type, Hail-immune, `Ice Shard`, `Icicle Crash`, weak to Fighting & Fire).
- **Skier Freya** `(12, 93)` (T12632, `Caspian` 3-0 solo + 3x `Copper Slash` cash = `+₽1,230`, PokéNav registered T12635): `Clefable ♀ Lv. 55` (`Meteor Mash`), `Cephalpalm Lv. 54` (OHKO'd by `Copper Slash`), `Snowtyv` (OHKO'd by `Copper Slash`).
- **Ace Trainers Alec & Josie** `(31/33, 133)` Double Battle (T12702, **`+₽7,848` + `₽412` copper = `+₽8,260`**, 2 Revives used): `Politoed ♀ Lv. 55` (`Water Absorb`, `Hydro Pump`), `Doedicrush ♀ Lv. 55` (Ground, held `Passho Berry`, `Protect`, `Thunder`, `DragonHammer`), `Overgrove ♀ Lv. 55` (Grass/Rock, `Seed Bomb`, `Rock Slide`), `Starmie Lv. 54` (`Hydro Pump`, `Recover`). *(Doubles UI note: **white-flashing** sprite = selected target; default single-target = **Foe Right**, `Left` = **Foe Left**; multi-target spread moves [`Surf`, `Discharge`, `Hyper Voice`] also require 1 confirmation `A` on the target pulse. Party switcher always starts on Left Top in Doubles.)*
- **Sage Gimel** `(32, 115)` (T12764, 0 items, +1x `Copper Slash` `₽420`!): `Pangshi ♂ Lv. 55` (Ghost/Fighting, `Drain Punch`, `PhantomForce`), `Chandelure ♂ Lv. 53` (OHKO'd by `Ares` `Crunch`), `Neurtilus ♂ Lv. 55` (`Thunderbolt`).
- **Sage Dalet** `(35, 108)` (T12774, `Caspian` 2-0 OHKO solo w/ `Aqua Tail`, 0 items!): `Darmanitan ♂ Lv. 54`, `Darmanitan`.
- **Skier Aisha** `(18, 108)` (T12816, `Caspian` 2-0 solo w/ 4x `Copper Slash`, 0 items, **`+₽2,592` + `₽1,680` copper = `+₽4,272`!**): `Glacerpent Lv. 53` (`Dragon Rage`), `Togetic ♂ Lv. 54` (`Wish`).
- **Boarder Slushy** `(24, 99)` (T12845, 0 items, 1 faint [`Shellie` to end-turn Hail after living at 8/214!], **`+₽2,268` + `₽420` copper = `+₽2,688`!** — 5 level-ups!): `Snorunt ♂ Lv. 51` (`Protect`), `Albongo ♂ Lv. 55` (Ice/Normal, **`Slush Rush`**, `Icicle Crash`, `Double-Edge` — hits hard!), `Scrafty ♀ Lv. 54` (`Crunch`).

## Unfought / Noted Trainers & Branches
- Two purple-helmet Bikers facing each other on the upper overpass `(21, 9)` & `(24, 9)`.
- Horizontal metal stair `(30..31, 33)` and trainer spotted south of `(26, 30)` (T12111).
5. **South Canyon & Crashed Red Railcar/Bus (`(36, 73)` -> `(47, 88)+`, T12218–T12221):**
   - Straight south from `(36, 73)` down wide horizontal staircase **`(35..36, 83)`** (weather softens from hail to gentle snowflakes!).
   - Noted **horizontal `Rock Climb` cliff** on west wall **`(33, 87..88)`**.
   - Climbed diagonal silver stair `/` `(38..39, 90..91) -> (40, 88)` past a **crashed red railcar/bus** buried in snowdrifts `(40..44, 83..86)`, then east across `(47, 88)` and down diagonal stair `\` `(2, 13)` into **`Quiet Valley`** (secret bright-snow sunlit valley nestled NE of `Wood Avens`, name verified on Fly Map T12237!).
6. **`Quiet Valley` (Optional Side Valley East of South `Route 20`, T12222–T12237):**
   - Contains a 2-tree rare **Berry patch** on dark grey soil at **`(17..18, 13)`** *(initially mistook its dark round soil mound for a shrine until matching `Route 18 (16..19, 9)`'s identical 4-tree Berry patch on T12308!)*.
   - Continues east across ramp `(26, 18) -> (27, 17)` and stairs `(32..33, 17) -> (33, 15)` to a **surfable alpine river `(46, 10..18)`**. Both east river branches are sealed by solid 2x2 submerged rocks at **`(49..50, 10..11)`** and **`(49..50, 17..18)`** (both verified impassable T12231–T12233; south bank `(48, 19)` is a sheer white snow drop-off).
- **SW Trail -> `Otto's Base Camp` `(25, 122)` (T12570–T12649!):**
  - South from `(21, 62)` through SW snow clearing past **Ace Trainer Tessa** `(19, 73)` -> wide double horizontal staircase **`(18..19, 79..80)`** -> between two non-triggering skaters `(15, 83)` & `(23, 83)` -> curve SW `(13, 88)` -> south down canyon past **Skier Freya** `(12, 93)` -> south past unvisited tall-grass west opening `(4..8, 106..109)` -> double horizontal staircase **`(11..12, 117..118)`** -> wrap around bottom pines `(8, 126) -> (17, 126)` -> north to `(17, 116)` -> east to **`Otto's Campsite (25, 122)`** (yurt + grumpy `Togepi` `(26, 121)`): offers **FREE FULL HP/PP HEAL (`Rest`)**, **`Holistics`** herbal shop, and **`Advice`**!
  - **Otto's `Holistics` shop stock (verified T12790–T12791):** `Energy Powder ₽900` (60 HP), `Energy Root ₽1,700` (120 HP), `Heal Powder ₽1,000`, `Mental Herb ₽100`, `White Herb ₽100`, `Power Herb ₽200`, `Stick ₽200`, `Kelpsy/Qualot/Rabuta Berry ₽500`.
  - **East-Glacier Sage Staircase (`(33..34, 123)` -> `(33, 99)`, climbed T12742–T12799):** Double horizontal stairs at `y=123, 121, 114, 107` past defeated **Sage Gimel `(32, 115)`** & **Sage Dalet `(35, 108)`** to enclosed summit terrace `(31..39, 99..103)` holding meditating shirtless **Grandmaster Sage `(34, 102)`** (one-time **Ice-type Move Tutor**: teaches *"the breath technique to summon the North Wind"* to any one Ice-type — **UNCLAIMED**, declined T12800 since no Ice-type in party). Thin sky-blue north drop-off ridge runs across **`y=98`** blocking direct north access from `(32, 99)` to the uncollected **dark-blue rare item ball at `(32, 96)`** (must approach from the north side, likely past `Rock Climb` cliff `(33, 87..88)`!).
  - **SOUTH Exit -> Upper `Wood Avens` Snow Plateau -> NEW WEST ROUTE (VERIFIED T12705–T12711!!):**
    - From Otto's tent `(25, 123)`: east to `(32, 124)` -> straight south through defeated **Ace Trainers Alec & Josie** `(31/33, 133)` -> SW open snow `(26, 138) -> (18, 138)` -> descend double horizontal stairs **`(17..18, 142)`** -> seamless **`Wood Avens (18, 3)`** upper snow plateau (weather clears from Hail to gentle snow!).
    - Head west `(18, 3) -> (10, 3)` -> note unvisited south opening `(7..10, 7)` (probably above `Wood Avens (8, 13)` `Rock Climb` cliff!) -> climb west stair **`(6, 3..4)`** -> cross **`Wood Avens (0, 2)`** into massive new western frozen-lake route at **`(84, 8)`**!
- *(Explored T12273–T12285: `Route 18 (25..26, 7)` metal stairs = `Fossil Stratum / Shard Quarry`, see `Locations/Route19.md`.)*

## Items Collected
- **`Snowball`** — `(9, 6)` (T12120)
- **`Max Potion`** — `(28, 62)` (T12189)
- **`Green Shard`** — `(26, 67)` (T12192–T12193, cyan mound; **`(27, 66)`** & **`(27, 68)`** uncollected)
- **`Lucky Egg`** — Secret East Cliff `(9, 9)` inside Cuttable Garden (dark-blue Ball behind `Cut` bushes, T12209!)
- **`NeverMeltIce`** — `(32, 96)` dark-blue rare item ball (T12869; reached via north corridor above Otto's camp -> diagonal silver stair `/` `(25, 90..91)` -> `(31, 89)` -> south to `(31, 96)`!).
- **`Whispering Tundra` — West Cliff Monolith Overlook (`Route 20 (0, 107)` -> seamless `(22, 10)`, gentle snow, Fly Map red dot `(col 8, row 4)`, T12878–T12885):** Scenic enclosed overlook west of the SW tall-grass gap `(4..8, 106..109)`. Contains 4 dark weathered holey standing stones (`(10..11, 11)`, `(14, 10)`, `(17, 10)`, `(20, 11)`) curving north of a flat 3x3 pale frost square `(14..16, 13..15)` bordered by 4 yellow clover plants (non-sliding; `(14, 10)` & `(11, 11)` gave no dialogue prompt T12882–T12883). Sealed west (`x=6` triple cliff) & south (`y=16..18` ridge). *(Likely future/legendary or Glaceon evolution landmark!)*
- **Secret Static `Zen Mode Darmanitan ♀ Lv. 40` (`Brigid` — Box 2):** Hidden under thick snow heap at **`(23, 89)`** (north corridor above Otto's camp via `(18, 117)` past `Skier Aisha (18, 108)` & `Boarder Slushy (24, 99)`). Melted with `Vulcan`'s `Flash Fire` and caught 1st ball in Ultra Ball (T12860)!
- **Secret Under-Bridge Static Boss `Draclobba ♂ Lv. 50` (`Grendel` — Box 2):** Hidden underneath the ruined highway overpass at **`(22, 39)`** (reached via double horizontal stairs `(33..34, 33)` -> diagonal silver stair `/` `(29, 37)` -> underpass `(24, 39)`). Held `Fighting Gem`, custom battle text (`"Brawl under the bridge!"`); caught paralyzed in Ultra Ball (T12945), unblocking the west passage under the highway!
