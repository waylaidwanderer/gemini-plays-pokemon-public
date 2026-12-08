# Route 15 (North Athanto)

## Overview
- Connected south to **Route 14** north cliff stairs (`Route 14 (18, 7)` -> `Route 15 (18, 47)`, arrived turn 8543).
- Leads north toward **Wood Avens** (major 4-way North Athanto hub town, rumored Gym #5).

## Verified Mechanics
- **Stepping-Stump Hopping Puzzle (`y=33..43+`):**
  - Verified turn 8546 (from `(20, 39)`: `Left -> (18, 39)`, `Right -> (20, 39)`, `Down -> (20, 41)`, `Up -> (20, 39)`) and turn 8549 (`(16, 37)` -> `Left -> (14, 37)`).
  - Each directional press **hops 2 tiles** onto a stump at `(x±2, y±2)` (player coord `(x, y)` sits on the upper rim of the stump cap; bark base draws into `(x, y+1)`).
  - Adjacent `(odd x, even y)` stumps (e.g. `(15, 36)`, `(17, 38)`) do **NOT** block 2-tile hops across `(even x, odd y)` stumps (`(16, 37) -> (14, 37)` hopped cleanly past `(15, 36)` on turn 8549!).
  - **Input timing note:** Rapid un-paused directional sequences can drop trailing hops during the 2-tile hop animation (turn 8547 `["Left","Left","Up","Left","Up"]` completed 3 hops `(20,39)->(16,37)` and stopped, likely due to hop duration or an incoming Match Call). Interleave `sleep 250` or use short batches of 3–4 hops.
  - Spotted mushrooms (e.g. `(20, 37)`, `(13, 38)`) and flowers are NOT stumps and block hops.
  - **NW corner `(8..14, 33..37)`:** Confirmed empty dead-end corner (pine tree at `(8, 34)`, no item balls, turn 8549).
  - **Trees do NOT block 2-tile stump hops (verified turn 8577):** Hops jump straight over pine trees (`(13, 19) -> Left -> (11, 19)` jumped right over the pine tree at `(12, 19)`!). Only destination tile `(x±2, y±2)` must be a stump or grassy plateau!
  - **Plateau-to-Stump Bridges (verified turn 8553):** Stump caps sit at elevated plateau height — you can hop directly between a stump and an adjacent grassy cliff terrace (`(22, 43) -> Right -> (24, 43)`).
  - **Cliff-Wall & Tall-Fern Mechanics (verified turn 8635):**
    - Stumps CAN hop straight over 1-tile north/east/west dark cliff walls onto walkable grass (`(26, 34) -> Up -> (26, 32)` and `(13, 34) -> Up -> (13, 32)`).
    - Dark-green spiky ferns are **walkable tall grass** (NOT solid bushes!).
  - **South Stump Field — Side Alcoves & Main Route:**
    - *East pond alcove `(26..33, 21..32)` (checked turns 8634–8636):* Via `(25, 46) -> (23, 46) -> (21, 46) -> (21, 38) -> (27, 38) -> (27, 40) -> (30, 40) -> (30, 36) -> (26, 36) -> (26, 34) -> Up -> (26, 32)` -> tall ferns + enclosed 5x4 Surf/fishing pond `(29..33, 21..24)`. *(Wood Avens Lumberjack Dad `(20, 24)` hints he found a **"blue hole"** in Route 15 lumberwoods with a possible rare Pokémon at the bottom — likely Dive/Surf/Good Rod here!)*
    - *NW Bright Powder alcove `(4..13, 30..37)` (checked turns 8638–8645):* From `(21, 40)` on `(odd, even)` grid -> `Left -> (19, 40) -> (17, 40) -> (17, 36) -> (13, 36) -> (13, 34) -> Up -> (13, 32)` -> **`Bright Powder`** blue item ball at **`(4, 32)`** (**COLLECTED turn 8643!**). Pine tree `(6, 38)` blocks south access to `(4, 39)` item ball (reach `(4, 39)` via `(14, 37) -> (14, 35) -> (10, 35) -> (10, 37) -> Down -> (10, 39)`).
    - *MAIN ROUTE NORTH via `(18, 33)` (SOLVED through `(28, 12)`, turns 8646–8652!):* `(20, 41) -> (20, 43) -> (22, 43) -> (24, 43) [Big Jack] -> (24, 37) -> (22, 37) -> (22, 35) -> (18, 35) -> (18, 33) -> (18, 31) -> (17, 27) -> (17, 19) -> (11, 19) -> (11, 15) -> (5, 15) [Charlie]` -> walk south through tall ferns `(5, 16) -> (5, 17) -> (6, 17) -> (6, 20)` -> hop **`Right -> (8, 20)`** onto `(even x, even y)` grid -> `(10, 20) -> (10, 18) -> (16, 18) -> (16, 24) -> (20, 24) -> Right -> (22, 24)` [east plateau] -> walk to `(20, 21)` -> hop `Up -> (20, 15) -> (22, 15) -> (22, 17) -> (24, 17) ->` **`Right -> (26, 17)`** *(NOTE: `(24, 17) -> Down -> (24, 19)` is blocked; `(26, 17)` is walkable **behind the top row of the 2x2 pine tree**!)* -> walk `(26, 16) -> (28, 16) [behind pine top] -> (28, 12)` -> hop `Left -> (26, 12) -> (24, 12) -> (24, 8) -> (22, 8) -> (22, 6)`.
  - **Secret Forest Payphone `(29, 8)`** (checked turn 8654): Reached north through ferns from `(28, 12)`; calls back home for `₽50` (wallet verified `₽11,665`!).
  - **Final Exit Path to Wood Avens (SOLVED turns 8658–8662!):** From `(22, 6)`: `Down -> (22, 8) -> Left -> (20, 8) -> (18, 8) -> Down -> (18, 10) -> (18, 12) -> Left -> (16, 12) -> (14, 12) -> (12, 12) -> Up -> (12, 10) -> Left -> (10, 10) -> (8, 10) -> Left -> (6, 10)` -> **`X Sp. Atk`** item ball at **`(4, 9)`** (**COLLECTED turn 8659!**) -> north through ferns to `(6, 4)` -> side-stairs **`(7, 4) -> Right -> (8, 5)`** -> east to `(12, 5)` past `Psychic Marc (13, 5)` & trainer `(13, 8)` -> north stairs **`(14..15, 4)`** -> **Wood Avens**! *(Note: `(22, 4) -> (22, 2)` is a tiny 3-tile ledge blocked west by pine tree `(20, 2)`.)*
  - *Note on Bike:* Holding `B` on the Bicycle bunny-hops in place (`Select`), NOT used for crossing stumps (stumps auto-hop 2 tiles on foot; `sleep 300` between hops prevents dropped inputs).
  - *Uncollected spotted item:* PokéBall at **`(4, 39)`** (SW plateau via `(10, 37) -> (10, 39)`).
  - *Match Call flavor:* **Cap'n Zander** called turn 8640–8642 mentioning the stowaway girl on `SS Rumwagon` disappearing whenever he looks for her.

## Landmarks / Trainers / Items
- **`Psychic Marc` `(13, 5)` (DEFEATED turn 8681, `+₽2,052` w/ Amulet Coin -> wallet `₽13,717`, PokéNav Match Call; lore: `"A troubled mind, a troubled soul... Your past..."`):**
  - **`Slepnolly ♂ Lv. 35`** (evolved `Dolleep`, Psychic, `<50 Spe`, `Confuse Ray`, Psychic move).
  - **`Inculamb ♀ Lv. 38`** (weak to Steel `Iron Head` -> Psychic/Fairy!, `Protect`, `385 EXP`).
  - *Level-ups:* `Shellie -> Lv. 40` (`148/83/75/89/80/51`), `Electra -> Lv. 37` (`106/77/57/84/55/94`).
- **`Psychic Jenna` `(13, 8)` -> stepped to `(13, 7)` (DEFEATED turn 8702, `+₽1,998` w/ Amulet Coin -> wallet `₽15,715`; twin lore w/ Marc: `"A long and winding path... Your future...!"`):**
  - `Medicham ♀ Lv. 36` (Fighting/Psychic, `>61 Spe`, OHKO'd by `Orpheus` `Chatter`!).
  - **`Serenight ♀ Lv. 37`** (evolved `Cozycoon` luna-moth, Bug/Psychic, `>60 Spe`, `Psybeam`, `Signal Beam` — finished by `Ares` `Feint Attack`).
  - *Level-ups:* `Ares -> Lv. 38` (`101/87/103/51/96/60`, skipped `Scary Face`), `Orpheus -> Lv. 37` (`121/66/79/79/83/63`).
- **`Pro Wrestler Big Jack` `(26, 43)` -> stepped to `(25, 43)` (DEFEATED turn 8571, `+₽1,368` w/ Amulet Coin, PokéNav Match Call):**
  - `Sudowoodo ♂ Lv. 35` (Rock, no Sturdy, OHKO'd by `Shellie` `Surf`, `720 EXP`).
  - `Ursaring ♂ Lv. 38` (Normal, `>50 Spe`, `Slash`, `950 EXP` — flinched & finished by `Caspian` `Iron Head`).
- **`Ninja Boy Charlie` `(5, 14)` — disguised as pine tree `(5, 12..13)`! (DEFEATED turn 8620, `+₽864` w/ Amulet Coin):**
  - `Whirlipede ♀ Lv. 36` (Bug/Poison, `<50 Spe`, no Speed Boost, `Bug Bite`).
  - **`Kabukin ♂ Lv. 36`** (custom Ghost + Bug/Grass — **weak to Fire & Flying!**, `<61 Spe`, `Shadow Punch`, `Dig`).
  - `Swalot ♂ Lv. 35` (pink color variant, Poison, `<50 Spe`, `Stockpile`, `Swallow`, `Encore` — use 1-turn `Mud Bomb` instead of 2-turn `Dig`!).
  - *Level-ups:* `Orpheus -> Lv. 36` (learned **`Hyper Voice`** over `Double Kick`!), `Vulcan -> Lv. 36`, `Caspian -> Lv. 38` (skipped `Rain Dance`; did NOT evolve at Lv. 38 -> watch Lv. 39–40!).
- *Note:* **Match Call** rematch request received from **Sabrina (Route 6)** on turn 8551.
