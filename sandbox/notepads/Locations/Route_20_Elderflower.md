# Route 20 — Deep Glacier Valley, Onsen Bathhouse, & Fort Elderflower

## Route 20 — Deep Glacier Valley (`East Entry: (47, 25) <-> Route 19 (0, 8)`, `Entered Turn 10180`)
- **Signpost `(44, 24)` (`Verified Turn 10181`):** `"- Route 20 - / Deep Glacier Valley"`
- **Regional Map Topology (`Verified Turns 10048, 10470, & 10646–10651 via PokéNav -> Athanto Map`):**
  - **`Onsen Bathhouse (10, 3)`** connects exclusively **SOUTH** into **Western `Route 19 (10, 4)`** (`stairs at Route 19 (19..21, 5..0)`), rather than directly off `Route 20`.
  - **`Route 20` `(9, 3..5)`** connects **`Wood Avens (9, 6)`** on the south (`stairs (17..18, 142)`), **`Route 19 (10, 4)`** (`(47, 25)`) & **`Cuttable Garden`** (`(47, 65)`) on the east, and **`Fort Elderflower (9, 2)`** on the north — **CRITICAL TOPOLOGY (`Verified Turns 10644–10651`):** `Route 20`'s northern border stairs `(24..25, 1..3)` sit above a **one-way SOUTHWARD ledge `(24..25, 4)`** (`surrounded by solid cliff walls & pine trees across y = 3..4`), meaning `Fort Elderflower (9, 2) -> Route 20 (9, 3)` is a **one-way southbound drop**!
  - **True Ascent Loop (`Route 20 (17..18, 142) -> Upper Wood Avens (9, 6) -> Route 21 (5..8, 6) -> Camp Tarragon (4, 6) -> Route 22 (4, 3..5) -> Mt. Thunder (4, 2) -> Route 23 (5..8, 2) -> Fort Elderflower (9, 2)`, `Verified Turns 10650–10652`):** On `Athanto Map`, **`Wood Avens (9, 6)`** exits **WEST** onto **`Route 21 (5..8, 6)`** to **`Camp Tarragon (4, 6)`** (`the Tarragon encampment Willow directed us to find!`), then climbs **NORTH** along **`Route 22 (4, 3..5)`** to **`Mt. Thunder (4, 2)`** (`with Peak of Kings at (2, 2)` and **`Route 23 (5..8, 2)`** running east into **`Fort Elderflower (9, 2)`**)! Note also that on `Route 20`'s Eastern Flank above `North Wind Sage (34, 102)`, a one-way southward snow ledge `(31..35, 98)` blocks climbing north from `(33, 99)` (`with an uncollected Blue Item Ball visible above the ledge at (32, 96)`, `Verified Turn 10464`).
- **Items & Landmarks:**
  - **Terrain, Snowfall Settling, & Elevation Contour Rules (`Verified Turns 10185 & 10196–10201`):**
    - **Snowfall Batching & Alpine Natural `Hail` Zone (`Verified Turns 10236–10248, 10349, & 10392`):** `Route 20` has continuous falling snow particles causing `~4.5s [SETTLE]` per `press_buttons` call, and both the high western summit (`x <= 18`) AND the Eastern Flank ascent (`e.g. (33, 115)` vs `Sage Gimel`) trigger active **in-battle `Hail` weather** (`buffeting non-Ice/non-SafetyGoggles Pokémon for 1/16 Max HP each turn; only the low southern Wood Avens border around (32, 133) had clear weather!`). Always batch verified multi-tile stretches into a single `press_buttons([...])` list rather than looping individual button calls inside `run_code`.
    - **Contours, Trick-Hop Stones, & Eastward Ledge `(16, 36..38)` (`Verified Turns 10219–10221`):** Subtle pale blue-white horizontal lines across snow (`e.g. (30..32, 20)`) are one-way southward snow ledges, and small diagonal gray rocky wedges (`e.g. (36, 20)`) mark vertical cliff step boundaries. Small white oval cliff stones (`e.g. (19, 33..35)`) require simultaneous `B + Dir` Acro-Bike trick-hopping. The southern 2-column diagonal white stone staircase `(30, 37) <-> (27, 39)` leads into a closed underpass basin `(17..27, 36..44)` bounded on the west by an **east-facing** one-way ledge `(16, 36..38)` (`drops east from Western Plateau (15, 38) -> (17, 38); snow mound (19, 44) checked empty`). To reach the Western Plateau staircases `(11..12, 40..39) -> (11..12, 35..34)`, route outside the closed underpass basin (`check northern valley / southeastern rim`).
  - **Hidden Item Snow Mound `(40, 25)` (`interacted from (40, 26)`, `COLLECTED Turn 10183`):** **`1x Nugget`** (`worth ¥5,000`, stored in `Items` Pocket).
  - **Hidden Item Snow Mound `(29, 75)` (`interacted from (30, 75)` behind icy `HM01 Cut` bushes `(26, 67)`, `COLLECTED Turn 10287`):** **`1x Iron`** (`Medicine` Pocket). *(Snow mounds `(36, 36)`, `(33, 42)`, `(19, 44)`, `(42, 31)`, `(39, 6)`, `(17, 4)`, `(14, 18)`, `(9, 25)`, `(15, 31)`, `(8, 38)`, `(21, 47)`, & `(34, 67)` checked empty.)*
  - **Odd-Indented Rock Shrine `(35, 55)` (`Verified Turns 10267–10269`):** Ceremonial ring of 8 pine trees and blue flowers surrounding a snow-capped stone mound at `(35, 55)`: `"It's a rock with an odd indent."` (`Keystone / Shrine hook — return when matching item is found!`).
  - **Thick Snow Heap Static Encounter `(21, 56)` (`CLEARED & CAUGHT Turns 10271–10282`):** Interacting from `(21, 57)` prompts `"Feels like something might be hiding under this heap of thick snow... -> Maybe a Pokémon with a hot ability could melt it away! Wanna give it a shot? > Yes / No"`. Selecting `Seraph` (`Blaze`) melted the snow heap into a static **`#247 Darmanitan` ♂ `Lv40`** (`Zen Mode` lore! Caught first `Level Ball` & nicknamed **`Hanuman`**!).
  - **Item Ball `(28, 62)` (`interacted from (27, 62)`, `COLLECTED Turn 10283`):** **`1x Max Potion`** (`Medicine` Pocket).
  - **Blue Item Ball `(32, 96)` (`above 2-tier north-facing solid cliff wall (30..37, 98..99)`, reached via `(18..19, 79) -> (21..29, 84) -> (29, 84..94) -> (32, 95)`, `COLLECTED Turn 10739`):** **`1x NeverMeltIce`** (`+20%` Ice-type move power, stored in `Battle Items` Pocket; snow mound `(33, 81)` checked empty; verified `Turn 10740` that `(30..37, 98..99)` is a solid north-facing cliff wall, not a southward ledge).
  - **Cliff Mineral Nodule `(7, 119)` (`interacted from (7, 120)`, `COLLECTED Turn 10331`):** **`1x Cop. Apricore`** (`PokéBalls` Pocket). *(Snow mounds `(16, 78)` & `(13, 82)` checked empty; Secret Base vine trees at `(22, 81)` & `(12, 124)`.)*
  - **Southern U-Turn & `Otto's Winter Camp` `(25, 122)` (`HEALED & VERIFIED Turns 10332–10342`):**
    - From `(22, 67)`, descend stone stairs `(18..19, 79)` -> `(11..12, 118)` -> wrap east around the southern U-turn `(10..17, 125)` -> north along `x = 19` to `y = 114` -> east into **`Otto's Winter Camp` `(24..26, 120..122)`**:
      - **`Otto` `(25, 122)`** (interacted from `(25, 123)` — verified macro `["A", "sleep 1800", "A", "sleep 1500", "A", "sleep 1800", "B", "sleep 1800", "B", "sleep 8500", "B", "sleep 1800", "B", "sleep 1200"]`, `Verified Turn 10440`): **Free 6/6 Full Rest Healer** (`sets respawn point`), **`Holistics` Herbal Shop** (`Energy Powder ¥900`, `Energy Root ¥1,700`, `Heal Powder ¥1,000`, `Mental Herb ¥100`, `White Herb ¥100`, `Power Herb ¥200`, `Stick ¥200`, `Kelpsy Berry ¥500`+), & **`Advice`** (`warns not to underestimate the freezing cold`).
      - **`Togepi` `(26, 121)`**, **Field PC `(26, 120)`**, & **Southern `Wood Avens` Border Stairs `(17..18, 142)`** (`reached via (32, 133) -> (28, 136..138) -> (21, 138..141); snow mounds (27, 136) & (21, 142) checked empty, Verified Turns 10379–10381`).
  - **Frozen `HM01 Cut` Trail `(26, 67)` -> Secret `Cut` Grove (`Route 20 (47, 65) <-> Grove (0, 21)`, `CLEARED Turns 10284–10294 & 10686`):**
    - Bright cyan snow-covered ice crystals (`(26, 67)`, `(27, 66)`, `(27, 68)`) and snow-topped bonsai shrubs (`(7..11, 7..11)`) are `HM01 Cut` / smashable targets (`chopped on a single A press`; **respawning Gem/Shard drop mechanic (`Verified Turns 10297–10298 & 10686`):** chopping the cyan ice crystals directly yields loot such as `1x Steel Gem` `(26, 67)`, `1x Ghost Gem` `(27, 68)`, and `1x Red Shard` `(27, 66)`, and the crystals respawn when `Route 20` reloads!). Note also that yellow winter ground flowers (`e.g. (21, 65), (21, 67)`) are walkable terrain decorations (`Verified Turn 10685`).
    - Behind `(26, 67)`, climb side-stairs `(35, 74)` (`optional 2nd Blaze snow heap at (37, 71)`) and the 7-tier diagonal stone staircase `(39, 71) -> (46, 65)` east across `Route 20 (47, 65)` <-> **Secret `Cut` Grove `(0, 21)`** (`vertical offset -44`), then zig-zag north via stairs `(9..10, 21)` -> `(1..2, 16)`:
      - **Blue Item Ball `(9, 9)` (`behind Cut shrub (9, 10)`, `COLLECTED Turn 10293`):** **`1x Lucky Egg`** (`+50% EXP` Held Item, stored in `Battle Items` Pocket!).
      - **Secret Base Vine Tree `(5, 6)`** & **Cuttable Garden Owner `(10, 7)`** (`"This is my Cuttable Garden. Leave the inconvenient trees alone."`).
  - **Crashed Red Cable Car Plateau `(40..48, 84..93)` & Secret Eastern Alpine Berry/Surf Sub-Map (`Route 20 (50, 87) <-> Sub-Map (2, 13)`, `CLEARED Turns 10688–10714`):**
    - From `(35, 74)` (`behind cyan Cut crystals (26..27, 66..68)`), walk south along `(35, 74..91)` (`stairs at (35..36, 83); snow mound (36, 92) checked empty`) and climb diagonal stairs `(38, 90) -> (39, 89)` onto the Crashed Red Cable Car plateau (`non-interactive snow-buried red cable car at (40..45, 83..86); north-facing 2-tier cliff wall at (43..50, 94..95)`).
    - Climbing east side-stairs `(50, 87)` crosses into a snow-particle-free Eastern Alpine Sub-Map `(2, 13)` (`bounded on the north by a multi-tier Rock Climb wall y = 7..11, Secret Base Vine Tree (14, 13), & Secret Base Cavern Wall (43, 8)`):
      - **Alpine Super-Effective Berry Rockplanter `(17..18, 13)` (`HARVESTED Turns 10705–10707`):** `(17, 13)` (`glowing cyan icicle-sword plant`) = **`1x Yache Berry`** (`halves super-effective Ice damage`); `(18, 13)` (`golden winged sapphire plant`) = **`1x Babiri Berry`** (`halves super-effective Steel damage`)!
      - **Alpine `Surf` Stream `(46..48, 9..18)` (`Verified Turns 10711–10713`):** Blocked from continuing past `x = 49` by twin river boulders `(49..50, 10..11)` & `(49..50, 17..18)`.
  - **Northern Valley Ascent & NW Alcove Item Ball `(9, 6)` (`COLLECTED Turn 10238`):**
    - From the central valley floor `(26, 18)`, climb side-stairs `(27, 18)` -> east around `(36, 16)` -> up stone stairs `(36..37, 11)` -> up side-stairs `(29, 7)` onto the northern summit `(12..28, 5..8)` (`passing north behind the inward-facing Cyclist pair at (21, 9) & (24, 9); note (24..25, 4) is a one-way southward ledge below northern return stairs (24..25, 1..3)`).
    - Climb NW side-stairs `(11, 6)` -> `(10, 5)` to collect Item Ball **`(9, 6)` = `1x Snowball`** (`Battle Items` Pocket), then descend `(11, 6)` to follow the Western Plateau (`x = 12..15`) southward.
- **Trainers (`Route 20`):**
  - **`Biker Antony & Biker Nikhil` `(21, 9) & (24, 9)` + `Biker Jak` `(23, 10)`** (`Black Ice Gang back-to-back gauntlet atop the northern highway overpass (23, 9), DEFEATED Turns 11778 & 11796` w/ `0` Bag items, `+¥2,640` + `+¥1,980` & PokéNav registration):
    - `Biker Antony & Biker Nikhil` (`2 + 2` Double Battle): `Pinsir` ♂ `Lv55` (`Mold Breaker`), `Weezing` ♂ `Lv55`, `Needeless` ♀ `Lv55` (`Flash Cannon`), `Ferrothorn` ♀ `Lv55`.
    - `Biker Jak` (`4 Pokémon` Single Battle immediately after): `Jolet` ♂ `Lv56` (`Drill Run`), `Skarmory` ♂ `Lv55` (`Falchiondive`), `Forretress` ♀ `Lv55` (`Sturdy`, `Explosion`), `Boombomb` `Lv53` (`Flamethrower`).
  - **`Boarder Slopez` `(13, 7..14)`** (`patrolling vertical snow-rail x = 13`, `DEFEATED Turn 10253`, `+¥1,484`):
    1. `Primeape` ♀ `Lv54` (`Fighting`; physical hit dealt 84 dmg to `85 Def` `Demeter`, OHKO'd by `Psychic`)
    2. `Lumitorto` ♀ `Lv53` (`Ice`-type igloo tortoise Fakemon; `Freeze-Dry`, `Ice Beam`, `Protect`)
  - **`Ace Trainer Ahmad` `(23, 48)`** (`4-way spinner between Western Plateau side-stairs (19, 50) & (26, 49)`, `DEFEATED Turn 10681` 6-0 w/ 0 items used & `Amulet Coin`; keeps Pokémon in `Dusk Balls` whose green particle burst looks like sparkles!):
    1. `Ithaquil` ♂ `Lv57` (`Fire / Fighting` [or `Fire / ...`] Fakemon holding **`Quick Claw`**; `Blaze Kick`, `Flying Press`)
    2. `Uvbeard` ♀ `Lv54` (`Fire / ...` solar-panel horned dragon Fakemon, `2x+` weak to `Ground`; `Heat Crash`)
    3. `Sunflora` ♂ `Lv55` (`Grass`, `2x` weak to `Flying`)
    4. `Tangela` ♀ `Lv56` (`Grass`, OHKO'd by `Athena`'s `Air Slash`)
  - **`Ace Trainer Tessa` `(19, 73)`** (`facing Up/4-way above stairs (18..19, 79)`, `DEFEATED Turn 10734` w/ 0 items used & `Amulet Coin`, `3 Pokémon`):
    1. `Elemink` ♀ `Lv57` (`Normal` -> transforms to match Terrain via **`Terraincast`** Ability; used `Psychic Terrain` -> `Psychic`-form + `TerrainPulse`; `<159 Spe`)
    2. `Rockem` Genderless `Lv56` (`Ice`-type [immune to `Hail`, `2x+` weak to `Fighting`] boxing ice-golem Fakemon w/ **`Mold Breaker`**; `Icicle Crash`)
    3. `Vinccino` ♂ `Lv57` (`Cinccino` evolution, immune to `Hail` [`Normal / Ground` or `Ice / Ground` or `Overcoat`], `<114 Spe`; `Bullet Seed` [non-`Skill Link`], `Bulldoze`)
  - **`Boarder Svalbard & Skier Danielle` `(17, 83) & (23, 83)`** (`Double Battle below stairs (18..19, 79)`, `DEFEATED Turn 10315` 5-0 w/ 0 items used!):
    1. `Froslass` ♀ `Lv54` (`Ice / Ghost`, OHKO'd Turn 1 by `Seraph`'s `Flamethrower`)
    2. `Incuram` ♂ `Lv55` (`Inculamb` evolution; `Aura Sphere`, `Protect`, status move)
    3. `Cinccino` ♀ `Lv53` (`Normal`, OHKO'd by `+1` `Psyche`'s `Pollen Puff`)
    4. `Glalie` ♀ `Lv53` (`Ice`, OHKO'd by `+2` `Psyche`'s `Pollen Puff`)
    5. `Heracross` ♀ `Lv52` (`Bug / Fighting`, OHKO'd by `+2` `Psyche`'s `Psybeam`)
  - **`Skier Freya` `(12, 101)`** (`DEFEATED Turn 10325` 3-0!):
    1. `Clefable` ♀ `Lv55` (`Fairy`, OHKO'd by `Seraph`'s `Sludge Bomb`)
    2. `Cephalpalm` `Lv54` (`Ice`-type squid Fakemon w/ `Ice Body`; `Hail`)
    3. `Snowtyv` ♂ `Lv53` (`Ice / Dark` bandit Fakemon, >156 Spe, OHKO'd by `Flamethrower`)
  - **`Ace Trainer Alec & Ace Trainer Josie` `(30, 133) & (34, 133)`** (`Double Battle near southern Wood Avens border, DEFEATED Turn 10376` w/ 0 items used, **`+¥7,848`** w/ `Amulet Coin`!):
    1. `Politoed` ♀ `Lv55` (`Water`; `Hydro Pump`)
    2. `Doedicrush` ♀ `Lv55` (`Rock / Dragon` [or `Rock / ...`] club-tailed glyptodont Fakemon w/ **`Lightningrod`**; `DragonHammer`, `Thunder`)
    3. `Overgrove` ♀ `Lv55` (`Pelagecko` final evolution, `Grass / ...`; OHKO'd by `Psyche`'s `Pollen Puff`)
    4. `Starmie` `Lv54` (`Water / Psychic`; `Hydro Pump`, `Psychic`)
  - **`Sage Gimel` `(32, 115)`** (`Bathrobe Onsen monk facing Right below Eastern Flank stairs (33..34, 114)`; **3 Pokémon** — watch for dark specialty Ball in slot 4 of his tray!):
    1. `Pangshi` ♂ `Lv55` (`Ghost`-type Spaceworld '97 Jiangshi panda; `Phantom Force`, `Destiny Bond`)
    2. `Chandelure` ♂ `Lv53` (`Fire / Ghost`; `Shadow Ball`, high-power Special coverage)
    3. `Neurtilus` ♂ `Lv55` (`Electric`-type Fakemon w/ **`Levitate`**; `Amnesia`, `Barrier`, `Recover` [5 PP], `Thunderbolt` — walled 100% by `Leech Seed` + `Flying / Ground` `Athena`!)
  - **`Sage Dalet` `(35, 108)`** (`Bathrobe Onsen monk facing Left below Eastern Flank stairs (33..34, 107)`, `DEFEATED Turn 10456` 2-0, `+¥2,016` w/ `Amulet Coin`; **2 Pokémon** — dark specialty Ball in slot 5!):
    1. `Darmanitan` ♂ `Lv54` (`Fire`; `Flare Blitz`)
    2. `Darmanitan` ♀ `Lv56` (`Fire`; `Superpower`)
  - **North Wind Ice-Type Move Tutor `(34, 102)` (`Verified Turns 10460–10462`):** Meditating Sage above `(33..34, 107)` offers: *"To any one Ice-type Pokémon of your choosing, I will teach the breath technique to summon the North Wind. Do you accept? > Yes / No"* (saved unused for an Ice-type Pokémon).
  - **Southern Highway Bridge Underpass Ambush `(23, 39)` (`CLEARED & CAUGHT Turns 10201–10218`):** Stepping under the shattered southern highway deck at `(23, 39)` triggered `"You get the feeling something is above your head."` -> static/scripted ambush battle against **`#280 Draclobba` ♀ `Lv50`** (`Dragon / Fighting`, Wallop Pokémon, `4'07"`, `15.9 lbs.`; moves: `Seismic Toss`, `Taunt`; flavor prompts: `"Draclobba gestures bodaciously!"` / `"Snow blows between concrete and rebar."`; caught first `Ultra Ball` & nicknamed **`Bellona`**!).
  - **Observed Wild Encounters (`Route 20`):**
    - `Wolfman` ♂ `Lv49` (`#263`, already caught as `Fenrir`)
    - **`Jolet` ♂ `Lv48`** (`#216`, Thunder Pokémon, **`Electric`**, Ability: **`Volt Absorb`**, signature move: `Bolt Chain`, immune to `Hail` chip?! — `CAUGHT Turn 10434` & nicknamed **`Ampere`**!)


---

## Onsen Bathhouse (`Regional Map (10, 3)`, `South Entry: (11..13, 48) <-> Route 19 (19..21, 1)`, `Entered Turn 10531`)
- **Exterior Courtyard & Side Trails (`y = 6..48`):**
  - **Basalt `Boruketel` Statue `(11..13, 8..10)` (`Verified Turn 10537`):** *"A basalt statue of Boruketel guards this inn. It looks ready for a tussle!"* Four `Boruketel` soak with white towels on their heads in outdoor hot springs `(6..7, 4..5)` & `(17..18, 4..5)`.
  - **`HM01 Cut` Side Lanes:** Multiple `Cut` bushes (`(7, 11)`, `(9, 20)`, `(17, 26)`, `(9, 29)`, `(10, 40)`, `(14, 42)`) and snow mounds (`(8, 26)`, `(7, 28)`, `(19, 25)`, `(19, 27)`, `(8, 34)`, `(16, 38)`, `(18, 41)`, `(6, 45)`) flank the grand stone staircase.
- **Main Ryokan Bathhouse Interior (`South Entry: (6, 24) <-> Exterior (12, 6)`):**
  - **Left Receptionist `(3, 19)` (`interacted from (5, 19)`, `Verified Turns 10541–10545`):** Offers **`"Would you like to stay the night? It will be ¥100."`** Heals party and warps into **Guest Room #1 `(3, 17)`** (`exits to (2, 14)`), where a camouflaged **Ninja Boy `(3, 16)`** ambushes with *"You feel as if you're being watched... -> Kiiiya! -> Did I surprise you? I'm honing my ninja skills with my brother. I guess our ninjutsu is too good if this room was listed as vacant!"* (`ukiyo-e painting (3, 14) depicts Mount Thunder`).
  - **Right Receptionist `(9, 19)` (`interacted from (7, 19)`, `CLEARED Turns 10574 & 10625–10628`):** Initially laments that `Moo-Moo` has fallen ill; once `Moo-Moo` is cured in the back dairy barn `(6, 3)`, gifts **`1x Zen Figurine`** (`Secret Base decoration`) and unlocks his **`Buy / Quit`** shop!
  - **`Camerupt` Dairy Barn (`Center North Door (6, 3)`, `CLEARED Turns 10592–10609`):** Feed **5 Berries of any kind** (`e.g. non-combat Pokéblock Berries like 2x Cornn, 2x Magost, & 1x Rabuta`) to sick **`Moo-Moo` the `Camerupt` `(10, 5)`** (`from (10, 6)`) to restore her to full health and unlock Grandpa's `Zen Figurine` + `Lava Milk` shop at `(9, 19)`.
  - **Women's Hot Spring Bath (`Right Orange Noren Curtain (10, 3) -> Up`, `CLEARED Turns 10610–10624`):** Soaking in the pool at `(30, 2)` is 4th Gym Leader **`Fabrizia`**, who encourages Iris that `Willow` is deeply remorseful and that there is still time to reach `Monty`, notes her father `Don Luciano` has an old work dispute with `Champion Stenvard`, and praises the bathhouse's herbal water as a rest hub for `Route 20`.
  - **`Willow` Hallway Cutscene `(6, 14)` (`CLEARED Turns 10558–10563`):** Stepping onto `(6, 14)` triggers **`Willow`** (`in a green bath outfit`), who admits she needed to de-stress from Monty and the hike to `Fort Elderflower`, warns Iris that the baths are gender-separated, and heads back out onto the trail toward `Fort Elderflower`.
  - **Hallway Maid `(8, 15)`:** Vacationing friend of Route 20 Ace Trainers (`Alec & Josie`).
  - **Guest Room #2 (`Lower-Right Door (10..11, 13)`, `Verified Turns 10565–10569`):** **`Kotora` Fanatic `(18, 16)`** (`with 3 Kotora cubs`) asks *"Have you happened to come across my precious Raitora, Kot? > Yes / No"* (`in-game trade / Raitora showcase hook!`).
  - **Guest Room #3 (`Upper-Left Door (1..2, 8)`, `Verified Turns 10576–10581`):** Vacationing ragtag hiking party (`"little hidden pro-Trainer spot"`).
  - **Guest Room #4 (`Upper-Right Door (10..11, 8)`, `Verified Turns 10582–10584`):** Off-duty `Charnushka Labs` Scientist `(17, 5)` & Engineer `(18, 3)`.

---

## Route 23 (`West Entry: (25, 47) <-> Mt. Thunder 1F (43, 7)`, `Entered Turn 11371`)
- **Topology & Progression Gates (`Verified Turns 11371–11382`):**
  - **Western `Peak of Kings` `Rock Climb` Cliff `(24, 48..49) -> (21, 45..46)` (`Verified Turn 11371`):** Immediately west of the `Mt. Thunder 1F (43, 7)` exit `(25, 47)`, a 4-tier `Rock Climb` cliff ascends west toward `Peak of Kings (2, 2)` (`requiring Fort Elderflower's 8th Gym Badge + Rock Climb unlock first`).
  - **Eastbound Chokepoint `(51, 32..35)` (`Verified Turns 11378–11382`):** `Route 23` features continuous snowfall particles (`///`-hatched snow ground is walkable; batch verified multi-tile steps). Both the northern cliff wall `(33..55, 30..31)` and the southern cliff ridge `(44..45, 38..45)` channel eastbound traffic through the 2-tile Double Battle pass `(51, 33..34)` between a downward-facing Sage `(51, 32)` and an upward-facing Trainer `(51, 35)`, continuing east along `(52..55+, 32..33)`. An elevated western terrace is visible above `(34, 32..33)` / `(33, 30..31)` with a stone arch at `(29..31, 28)`.
- **Items & Landmarks:**
  - **Gold TM Ball `(25, 52)` (`COLLECTED Turn 11373`):** **`TM44 Rest`**. *(Snow mound `(39, 45)` inside stone arch `(38..40, 44..45)` checked empty `Turn 11375`.)*
  - **Berry Rockplanter `(35..36, 31..32)` (`HARVESTED Turns 11380–11382` from `(36, 32)` facing UP at `(36, 31)`):** **`1x Kebia Berry`** (`halves super-effective Poison-type damage`).
  - **Trail Signpost `(64, 41)` (`Verified Turn 11440`):** `"- Route 23 - / KEEP OUT"` -> `"What an odd thing to write on a trail marking sign."`
  - **Southern `Rock Climb` Ledge `(51, 48)` (`Verified Turn 11709`):** Single-tier `Rock Climb` handhold north of the southern tall-grass strip `(45..55, 49..52)` (`leads to snow mound (52, 47)`). The cliff wall along `y = 52..53` is the impassable southern map border.
- **Trainers (`Route 23`):**
  - **`Veteran Gene` `(42, 49)`** (`spinning monk sprite, DEFEATED Turn 11727` 3-0 w/ `0` Bag items, `+¥2,320`):
    1. `Fowlemist` ♂ `Lv56` (`Steel / Flying`, `Blindside`; OHKO'd by `Seraph`'s `Flamethrower`)
    2. `Exploud` ♂ `Lv57` (`Normal`, fast/priority `Phat Sound` outspeeding `172 Spe Seraph`; 2HKO'd by `Flamethrower`)
    3. `Swalot` ♂ `Lv58` (`Poison`, `-1 Atk` status move, `Wring Out`; 2HKO'd by `Athena`'s `Earth Power`)
  - **`Veteran Dean & Punk Elisha` `(51, 32) & (51, 35)`** (`Eastbound Chokepoint Double Battle across y = 33..34`, `DEFEATED Turn 11431` 6-Pokémon total w/ `0` Bag items & `Amulet Coin`, `+¥5,628`, clear in-battle weather — no `Hail`!):
    - `Veteran Dean` (`3 Pokémon`):
      1. `Zoroark` ♂ `Lv58` (`Dark`, **`Illusion`** disguised across teams as `Punk Elisha`'s `Scrafty` ♀!; `<155 Spe`; contact move **`Crisis Claw`** deals neutral damage to `Water / Fighting` whose BP scales up sharply at low HP like `Reversal`/`Flail` and triggers `Rocky Helmet`)
      2. `Obakemono` ♀ `Lv59` (`Ghost / Dark`[?] final evolution of `Obakid`, `<105 Spe` on `Night Slash` but used fast/priority **`Destiny Bond`** outspeeding `169 Spe Seraph`!)
      3. `Joustorn` ♂ `Lv62` (`Steel / ...`, OHKO'd from 100% by `Lv62 Seraph`'s `Flamethrower`)
    - `Punk Elisha` (`3 Pokémon`):
      1. `Toxicroak` ♂ `Lv58` (`Poison / Fighting`, `<155 Spe`, `>105 Spe`; `Sludge Bomb`)
      2. `Heracross` ♀ `Lv56` (`Bug / Fighting`, `>105 Spe`; `Night Slash`, OHKO'd by `Athena`'s `Air Slash`)
      3. `Scrafty` ♀ `Lv58` (`Dark / Fighting`; `Crunch`)
  - **`Veteran Siobhan` `(61, 44)`** (`facing LEFT beside rock pile (63..69, 42..44)`, `DEFEATED Turn 11458` 3-Pokémon w/ `0` Bag items):
    1. `Togekiss` ♂ `Lv59` (`Fairy / Flying`, `<122 Spe`)
    2. `Slepnolly` ♀ `Lv58` (`Psychic`-type 3-headed 8-legged sheep Fakemon; `Psychic`)
    3. `Shivor` ♀ `Lv58` (`Ice / Dark`[?] dark-cloaked snow maiden Fakemon, Ability: **`Snow Warning`**, `>122 Spe`, `<183 Spe`; `Night Slash`, OHKO'd by `+1` `Psyche`'s `Pollen Puff`)
  - **Elderflower West Gate Dragon Guards `(71, 40)` & `(71, 46)`** (`stationed outside Fort Elderflower's west stone rampart wall x = 72`, plus a guard atop the battlements `(74, 32)`; verified `Turn 11833` that they are non-hostile town guards saying `"Hail. Be well."`, not trainers, and `(67..71, 47..52)` is a closed elevated snow mound).

---

## Fort Elderflower (`Regional Map (9, 2)`, `West Entry: (0, 48) <-> Route 23 (71, 43)`, `Entered Turn 11463`)
- **Entry & Story Cutscene (`(7, 47)`, `CLEARED Turns 11464–11468`):**
  - Round dark-gray stone clusters (`e.g. (5..14, 46..49)`) are **walkable cobblestone roads** (`continuous snowfall particles active`).
  - Stepping onto `(7, 47)` triggers **`Willow`**, who notes that the locals are cold toward outsiders, deduces that Fort Elderflower must hold Athanto's **8th Gym Badge** and the secret to climbing `Mt. Thunder`, and splits up with Iris: `Willow` investigates the **North side**, while directing Iris to **ask the Tavernkeeper if they know anything about a Gym Leader**.
- **Lower Fort Elderflower Layout & Tavern Entrance (`Verified Turns 11470–11505`):**
  - **Locked Town Houses:** Regular residential doors in Lower Fort Elderflower (`e.g. (27, 54)`) are initially barred (`"The door is tightly locked. Seems they don't want visitors."`) until **`Townsfolk Bouncer & Townsfolk Patron`** at the Tavern entrance `(40, 47)` are defeated (`"I'll tell the barkeep you're with me, and tell folks around town to give you a real chance. Welcome to Fort Elderflower, young'in."`, `Verified Turn 11508`).
  - **Key Gates & Stairways (`Verified Turns 11586–11613`):**
    - **West Gate `(0, 48)`** (`<-> Route 23 (71, 43)`).
    - **South Gate `(33, 63)`** (`leads one-way south to Route 20`).
    - **North Citadel Stairway `(33, 36..32)` (`VERIFIED OPEN Turn 11624`):** Climbs directly onto the Middle North Citadel dark-brick courtyard `(33, 31)` (`use "hold Up 2500" rather than unspaced ["Up"]*6, which drops 2 steps on slow-animating stairs!`). Blonde townswoman at `(29..30, 28)` warns outsiders not to cause trouble; **Middle Citadel Guard Hall `(39, 29)`** (`Verified Turns 11629–11634`) houses a seated Citadel Guard `(7, 3)` asking for **`"a suitably knightly Pokémon to keep me company"`** (`showcase/trade/gift hook!`) plus a patrolling guard; snow mound `(19, 28)` checked empty (`Turn 11638`); **Middle-West Citadel House `(6, 34)`** (`Verified Turns 11643–11646`) houses an **In-Game Trade** woman `(3, 3)` asking to trade an **`Aromatisse`** for her `"bad omen"` female Pokémon (`"Something about her just scares men away"`).
    - **Second Citadel Stairway `(11, 31..27)` -> Upper North Citadel & `Elderflower Archives / 8th Gym Keep (30, 17)` (`Verified Turns 11648–11668`):**
      - Climbs onto the Upper North Citadel `(11, 26)` (`snow mound (17, 18) checked empty`).
      - Talking to **`Willow` `(18, 18)`** triggers an eavesdropping cutscene at `(26, 18..19)` outside the dragon-crested **`Elderflower Archives` `(30, 17)`**, where twin 8th Gym Leaders **`Hem`** (`Mayor & Archivist`) and **`Locke`** (`disillusioned twin who resents inheriting their family's "miserable business"`) argue before `Locke` storms off to have dinner at the **Tavern**.
      - `Hem` reveals that Fort Elderflower's founders survived an ancient regional tragedy and kept a grand library of Athanto's history until a mysterious fire burned it down without leaving a single paper or fingerprint; since then, `Hem` has rebuilt the **Elderflower Archives** by computer (`using scouts and drones`), and confirms that both the **8th Gym Battle** and the **`Rock Climb` Hidden Machine** inside the Archives require **both twins (`Hem` & `Locke`)** present!
      - **Tavern Cutscene with `Locke` (`CLEARED Turns 11673–11685`):** Entering the Tavern triggers dinner with `Willow` (`free full party heal!`), after which `Locke` arrives and confesses his frustration that Athanto's League and absent Champion have left cities isolated while he is stuck typing at his father's archive terminal. `Willow` deduces the twins need `"a little family therapy"` in the same room and heads out, directing Iris: **`"See if you can find Hem, anywhere."`** (`Hem` said: **`"I'll be just outside of town. A non-native Pokémon was spotted nearby. I must study it for the Archives immediately!"`**).
      - **Upper North Citadel Backyard, `Tailwind` Tutor `(16, 8)`, & Hidden NW Gate `(0, 17) <-> Upper Route 23 (71, 12)` (`DISCOVERED Turns 11846–11859`):**
        - Walking north along the narrow west alley `x = 16, y = 19..9` (`west of Elderflower Archives`) reaches **Upper Citadel House `(16, 8)`**, where an elderly man at `(3, 3)` serves as the **`Tailwind` Move Tutor**!
        - Walking west from `(16, 9)` to `(4, 7)` and descending **Third/NW Citadel Staircase `(4, 10..15)`** reaches an isolated NW terrace exiting via **NW Gate `(0, 17) <-> Upper Route 23 (71, 12)`**!
        - **Upper `Route 23` Railyard, `Elderflower Coal Mine (54, 7)`, & `Hem` Rescue Trigger (`Verified Turns 11854–11885`):** Abandoned minecart tracks `(55..69, 9..10)` lead west to the **`Elderflower Coal Mine` entrance `(54, 7)`**, while walking south from `(51, 9)` around stone arch `(49..51, 14..15)` leads to **`Hem` at `Upper Route 23 (49, 16)`** (`stepping onto (51, 16) triggers Hem climbing Rock Climb cliff (48, 16..17) after the non-native Pokémon cries out, and Willow directs Iris back to the Tavern`). Returning to `Fort Elderflower Tavern` (`Turn 11872`) triggers `Willow`'s negotiation with `Locke` until a messenger bursts in (`"Hem's in trouble!"`, `Turn 11877`); stepping outside the Tavern onto `(39, 48)` (`Turn 11879`) launches a **3+3 Multi Battle alongside `Willow`** (`lead: Scrafty ♀ Lv67`) against **`Totem Boss Gallagore` ♂ `Lv67` (`+3 Def / +3 SpD`) + `Joustorn` ♂ `Lv67`** cornering `Hem` at `(33, 48)`!
    - **Overhead East Gate `(44, 39..41)` -> Eastern Mountain Pass -> Northern Flower-Meadow Sub-Map (`Fort Elderflower (49, 0) <-> Sub-Map (11, 45)`, `Verified Turns 11592–11613 & 11688–11695`):** Walk east under `(44, 39..41)` (`snow mound (52, 43) checked empty; SE exterior dead-end lane (50, 43..63) has an NPC at (50, 62..63) noting that a bald outsider bought the northern cabin for cheap`), climb steep stairs `(48..49, 35..33)`, and follow `x = 47..49` north (`around pale-blue troughs; blue winter ground flowers are 100% walkable!`) across `(49, 0) <-> Sub-Map (11, 45)` up `x = 9..11` to **Secluded Flower Cabin `(13, 11)`** (`locked on Turn 11612: "The door to this cabin is locked up tightly."`).
  - **Fort Elderflower Tavern `(40, 46)` — Doorway Double Battle (`(40, 47)`, `CLEARED Turn 11505`):**
    - Stepping onto `(40, 47)` between the two guards `(39, 47)` & `(41, 47)` triggers **`Townsfolk Bouncer & Townsfolk Patron`** (`4 Pokémon total`, `2 + 2`):
      1. `Druddigon` ♂ `Lv59` (`Dragon`; `Night Slash`, `Dragon Tail`)
      2. `Needeless` ♂ `Lv60` (`Ghost / Steel` [or `Ghost / Bug`/`Grass`, `2x+` weak to Fire, OHKO'd from 100% by `Lv62 Seraph`'s `Flamethrower`], `<75 Spe`, `Kurstraw` evolution; `Fell Stinger`)
      3. `Praxe` ♂ `Lv59` (`Bug / Steel` Spaceworld '97 `Pinsir` evolution; OHKO'd from 100% by `Seraph`'s `Flamethrower`)
      4. `Draclobba` ♂ `Lv60` (`Dragon / Fighting`; KO'd by `Seraph`'s `Sludge Bomb` + `Demeter`'s `Psychic`)
  - **Fort Elderflower Tavern Interior (`South Exit: (10..11, 9) <-> Exterior (40, 46)`, `Verified Turns 11510–11526` — serves as Fort Elderflower's combined Pokémon Center / Mart / Move Relearner hub!):**
    - **Left Bartender `(10, 2)` (`from (10, 4)`):** **Free 6/6 Full Rest Healer** (`sets respawn point`).
    - **Right Bartender `(16, 2)` (`from (16, 4)`):** **7-Badge Mart** (`Buy / Quit` — `PokéBall ¥200`, `Great Ball ¥600`, `Ultra Ball ¥1,200`, `Hyper Potion ¥1,500`, `Max Potion ¥3,000`, `Revive ¥2,000`, `Full Heal ¥800`, `Full Restore ¥5,000`+; no `Sell` option).
    - **PC Box Server `(17, 3)` (`from (17, 4)`).**
    - **Free Move Relearner `(12, 4)` (`from (13, 4)`):** Uses `< Pokémon >` `Left`/`Right` switcher; confirming `"Teach <Move>? > Yes"` opens the 5-row Move Summary screen immediately on that `A` press (`relearned Sticky Web on Electra over Signal Beam on Turn 11526`).
    - **Name Rater `(9, 4)` (`from (10, 4)`).**
    - **`DynamicPunch` Move Tutor `(5, 4)` (`from (6, 4)`, `Verified Turn 11530`):** Offers to teach **`DynamicPunch`** (`saved unused`).
    - **Retired Coal Miner `(4, 6)` (`from (4, 5)`, `COLLECTED Turn 11539`):** Listening to his story (`confirm "Care for an old sod to talk ye' ear off? > Yes"`) reveals that Elderflower was a coal town until the late 70s, after which roads were neglected and a foreign-backed Route 20 highway project a decade ago was mysteriously shut down overnight (`hinting at someone "at the top"`); also mentions `"that prancer Hem"` and gifts **`1x Ground Gem`** (`Battle Items` Pocket)!
  - **Lower Fort Elderflower Residential Buildings (`Unlocked after Turn 11508`):**
    - **House `(30, 45)` (`COLLECTED Turn 11545`):** Elderly woman at `(7, 3)` gifts **`1x Wise Glasses`** (`+10%` Special move power, `Battle Items` Pocket).
    - **Hall `(19, 44)` (`Verified Turns 11548–11559`):**
      - Elderly woman `(3, 2)` reveals that twins **`Hem and Locke`** (`from an ancient lineage`) guard Fort Elderflower's solemn, secretive **`"archive"`** (`"far more than just some dusty old tomes"`).
      - Retired coal miner `(1, 6)` recalls how the **Tarragon Tribe** used to march into town annually warning that blasting the mines open would incur the wrath of the guardian Pokémon of `Mt. Thunder`—until decades ago they stopped coming, and a Tarragon Sage hauntingly told him: **`"Our guardian is in chains."`**
    - **West House `(8, 44)` (`Verified Turns 11565–11569`):** **`Combee Guru`** `(3, 4)` (`surrounded by 6 Combee`): *"Heed! I am the Combee Guru. Should ye' be the Trainer of a well cared for male Combee, then I can unlock the power seated deep within him!"* (`high-friendship male Combee potential/evolution unlock`). *(Outdoor woman at `(13, 44)` thanks Iris for coming to Elderflower with good intentions.)*
    - **South House `(27, 54)` (`Quest Triggered & Voucher Claimed Turns 11572–11584`):** Entering triggers a distressed mother `(7, 3)` who begs Iris to find her kidnapped daughter (`"pale with black hair, about your age"`), abducted in the night by a stalking **biker gang** (`led by Rahul`) that left flower calling cards by their door (`father at (2, 6): "Hope you find the people who did this. It'll be a lot safer than if I do."`). Stepping south outside `(27, 55)` immediately triggers a cutscene at the **South Gate `(33, 63)`**, where the last Biker taunts `"Rahul's already saying they'll be together forever!"`, flees south, and drops an **`[OLD BAY ISLAND FERRY]` Voucher** (`good for one trip from the Mandrake Dock!`). *(Snow mound `(26, 55)` checked empty `Turn 11579`.)*
